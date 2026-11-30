# 04b. ETL z API USGS do PostgreSQL: paginacja i zapis partiami

[Lekcja 04: ETL NASA](04_etl_nasa_postgresql.md) | [Zadanie: zbuduj pipeline USGS](../zadania/04b_pipeline_etl_usgs_batch.md)

W ETL-u NASA pobieralismy jedna odpowiedz. Co zrobic, gdy wynikow jest znacznie wiecej i API oddaje je po kawalku? Zbudujemy osobny projekt pobierajacy trzesienia ziemi z amerykanskiego katalogu USGS. Pobierzemy maksymalnie piec rekordow, sprawdzimy je i zapiszemy poprawne do PostgreSQL. Dopiero wtedy poprosimy o kolejne piec.

```text
USGS: rekordy 1-5   -> transformacja -> zapis partii 1 (COMMIT)
USGS: rekordy 6-10  -> transformacja -> zapis partii 2 (COMMIT)
USGS: rekordy 11-12 -> transformacja -> zapis partii 3 (COMMIT)
```

## Jak rozni sie strona od partii?

**Paginacja** dotyczy pobierania. Zamiast zwracac wszystkie wyniki naraz, API pozwala pobierac je stronami. W USGS `limit=5` oznacza „zwroc maksymalnie piec wynikow”, a `offset=6` oznacza „zacznij od szostego wyniku”. Offset liczymy **od 1**, nie od 0.

**Partia** (ang. *batch*) to porcja danych, ktora nasz program przetwarza lub zapisuje razem. Te dwie wielkosci nie musza byc takie same: mozna pobrac 100 rekordow i zapisac je w partiach po 25. W tym projekcie **jedna strona API jest jedna partia wejsciowa**, zeby latwo bylo przesledzic caly przeplyw. Jesli strona ma piec rekordow, z czego dwa sa bledne, partia do bazy ma trzy rekordy, ale kolejna strona nadal zaczyna sie piec pozycji dalej.

Po co to robic? Mozemy zaczac zapis po pierwszej stronie, nie przechowujemy calego wyniku w pamieci i nie tracimy zatwierdzonych partii po bledzie w kolejnej. Koszt to wiecej zapytan HTTP i transakcji. Piec wybieramy na zajecia, zeby widziec kolejne kroki; w rzeczywistym projekcie wielkosc dobieramy do API, bazy i objetosci danych.

## 1. Przygotowanie projektu i odczyt jednej strony

Utworz w PyCharmie nowy projekt `earthquake_pipeline` z wlasnym `.venv`. Nie wklejamy kodu do projektu NASA. W terminalu nowego projektu zainstaluj zaleznosci:

```powershell
python -m pip install requests "psycopg[binary]" python-dotenv
```

Na razie wystarcza dwa pliki: `ingestion.py` i `main.py`. Mozesz tez otworzyc [pierwsza strone USGS w przegladarce](https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&eventtype=earthquake&starttime=2024-08-24&endtime=2024-08-27&minmagnitude=5&orderby=time&limit=5&offset=1). Odpowiedz to **GeoJSON**, czyli JSON ze struktura do zapisywania danych geograficznych. Nas interesuje lista `features`. Jeden jej element wyglada w uproszczeniu tak (wartosci przykladowe):

```json
{
  "id": "us_demo_001",
  "properties": {
    "place": "  Near City A  ",
    "mag": 5.3,
    "time": 1724544000000
  }
}
```

`id` jest obok `properties`, a nie w srodku. W `properties` sa miejsce, magnituda (liczbowa miara wielkosci trzesienia ziemi) i czas zdarzenia. W odpowiedzi jest tez `geometry` ze wspolrzednymi, ale nie potrzebujemy jej do tego projektu.

Plik `ingestion.py`:

```python
import requests


API_URL = "https://earthquake.usgs.gov/fdsnws/event/1/query"
START_TIME = "2024-08-24"
END_TIME = "2024-08-27"
BATCH_SIZE = 5


def fetch_page(offset: int) -> list[object]:
    params = {
        "format": "geojson",
        "eventtype": "earthquake",
        "starttime": START_TIME,
        "endtime": END_TIME,
        "minmagnitude": 5,
        "orderby": "time",
        "limit": BATCH_SIZE,
        "offset": offset,
    }
    response = requests.get(API_URL, params=params, timeout=10)
    response.raise_for_status()

    if response.status_code == 204:
        return []

    payload = response.json()
    if not isinstance(payload, dict) or not isinstance(payload.get("features"), list):
        raise ValueError("USGS: expected a list in features")

    features = payload["features"]
    if len(features) > BATCH_SIZE:
        raise ValueError("USGS: page larger than requested limit")

    return features
```

- `params` zawiera parametry dopisywane przez `requests` do adresu. Daty, typ zdarzenia, minimalna magnituda i sortowanie pozostaja takie same dla wszystkich stron. Zmieniac bedziemy tylko `offset`. `orderby=time` oznacza kolejnosc od najnowszych zdarzen.
- Staly historyczny zakres jest wygodny do cwiczenia. Data koncowa bez godziny oznacza tu polnoc UTC na poczatku 27 sierpnia, a nie caly 27 sierpnia. W trakcie paginacji nie przesuwamy okna czasu.
- `timeout=10` ogranicza czekanie na operacje sieciowe. `raise_for_status()` przerywa krok przy bledzie HTTP z grupy 4xx albo 5xx. Blednej odpowiedzi nie wolno odczytac jako „koniec danych”.
- `204 No Content` to poprawna odpowiedz bez body. W USGS moze oznaczac brak wynikow, wiec oddajemy `[]` **przed** `response.json()`. Zwykle puste `features: []` z odpowiedzia JSON tez da pusta liste.
- Gdy brakuje listy `features`, odpowiedz ma zly format. Podnosimy blad zamiast uznawac, ze wynikow nie ma. Odczyt nie ocenia jeszcze, czy poszczegolne rekordy w liscie sa poprawne.

Tymczasowy `main.py` na pierwszy krok:

```python
from ingestion import fetch_page


def main() -> None:
    features = fetch_page(offset=1)
    print(f"Pobrano rekordow: {len(features)}")
    if features:
        print(features[0])


if __name__ == "__main__":
    main()
```

Uruchom `python main.py`. Spodziewamy sie pieciu rekordow i podgladu pierwszego. Zmien w wywolaniu `offset=1` na `offset=6` i uruchom ponownie. Liczba moze byc ta sama, ale pierwsze `id` powinno sie zmienic. To dowod, ze prosimy o nowa strone, a nie drugi raz o te same rekordy. Wroc do `offset=1` przed kolejnym krokiem.

## 2. Transformacja: z jednej strony do jednej partii

Jeden wiersz w bazie to jedno trzesienie ziemi. Rozpoznajemy je po `event_id`. Nie zapisujemy calego GeoJSON jako jednej wartosci, bo chcemy moc np. wyszukac w SQL trzesienia od magnitudy 6 albo posortowac je po czasie.

| W API | W Pythonie | W PostgreSQL |
| --- | --- | --- |
| `id` | `event_id: str` | `TEXT PRIMARY KEY` |
| `properties.place` | `place: str` | `TEXT NOT NULL` |
| `properties.mag` | `magnitude: float` | `DOUBLE PRECISION NOT NULL` |
| `properties.time` | `occurred_at: datetime` | `TIMESTAMPTZ NOT NULL` |

Plik `transformations.py`:

```python
from dataclasses import dataclass
from datetime import datetime, timezone
from math import isfinite


@dataclass(frozen=True)
class Earthquake:
    event_id: str
    place: str
    magnitude: float
    occurred_at: datetime


def required_text(value: object, field: str) -> str:
    if not isinstance(value, str) or not value.strip():
        raise ValueError(f"{field}: expected non-empty text")
    return value.strip()


def normalize_earthquake(raw: object) -> Earthquake:
    if not isinstance(raw, dict):
        raise ValueError("Expected an earthquake object")

    event_id = required_text(raw.get("id"), "id")
    properties = raw.get("properties")
    if not isinstance(properties, dict):
        raise ValueError("properties: expected an object")

    place = required_text(properties.get("place"), "place")
    magnitude = properties.get("mag")
    if type(magnitude) not in (int, float) or not isfinite(magnitude):
        raise ValueError("mag: expected a finite number")

    milliseconds = properties.get("time")
    if type(milliseconds) is not int:
        raise ValueError("time: expected an integer in milliseconds")
    occurred_at = datetime.fromtimestamp(milliseconds / 1000, tz=timezone.utc)

    return Earthquake(event_id, place, float(magnitude), occurred_at)


def transform_page(
    features: list[object], offset: int
) -> tuple[list[Earthquake], list[str]]:
    clean = []
    rejected = []

    for position, raw in enumerate(features, start=offset):
        try:
            clean.append(normalize_earthquake(raw))
        except (ValueError, OverflowError, OSError) as error:
            rejected.append(f"Pozycja {position}: {error}")

    return clean, rejected
```

- `normalize_earthquake` zajmuje sie **jednym** surowym rekordem. `get(...)` daje `None` przy braku klucza, a dalsza walidacja rozstrzyga, czy taka wartosc jest dopuszczalna.
- `required_text` odrzuca brak tekstu oraz tekst skladajacy sie wylacznie ze spacji. Z poprawnego tekstu usuwa spacje z brzegow. Magnituda moze przyjsc jako `int` albo `float`, ale nie jako tekst lub `True`. `isfinite` odrzuca wartosci specjalne, np. nieskonczonosc.
- W API czas to liczba **milisekund od 1 stycznia 1970 w UTC**. `datetime.fromtimestamp` przyjmuje **sekundy**, wiec dzielimy przez 1000. `tz=timezone.utc` tworzy date z jawna informacja, ze to UTC. Nie uzywamy tu `fromisoformat` jak przy NASA, bo nie dostalismy tekstu z data.
- `transform_page` zajmuje sie **cala jedna strona**. Dla kazdego rekordu probuje zbudowac `Earthquake`. Blad walidacji lub niepoprawny zakres czasu trafia na liste odrzucen; nastepny rekord nadal jest sprawdzany. `enumerate(..., start=offset)` sprawia, ze pierwsze odrzucenie na drugiej stronie ma pozycje 6, nie 0. Nie jest to ID zdarzenia.

Przed dopieciem bazy sprawdz wynik. Do tymczasowego `main.py` dodaj import `from transformations import transform_page`, a `main()` zamien na:

```python
def main() -> None:
    features = fetch_page(offset=1)
    clean, rejected = transform_page(features, offset=1)
    print(f"Poprawne: {len(clean)}, odrzucone: {len(rejected)}")
    if clean:
        print(clean[0])
    for reason in rejected:
        print(reason)
```

Po `python main.py` pierwszy poprawny rekord jest obiektem `Earthquake`, a nie starym slownikiem. Zobacz, co sie stanie po chwilowym `features.append({"id": "demo_bad"})` tuz przed wywolaniem transformacji: poprawne rekordy zostaja, a jeden odpada z komunikatem o `properties`. Usun te linie po sprawdzeniu.

## 3. Tabela i konfiguracja polaczenia

W DBeaverze otworz konsole dla bazy, z ktorej korzystales w lekcji 04 (np. `nasa_events_lab`). Najpierw wykonaj `SELECT current_database();`, zeby sprawdzic nazwe bazy w aktywnej konsoli. Uzywamy innego schematu, `usgs`, wiec nie zmieniamy tabeli `eonet.events`.

```sql
CREATE SCHEMA IF NOT EXISTS usgs;

CREATE TABLE IF NOT EXISTS usgs.earthquakes (
    event_id TEXT PRIMARY KEY,
    place TEXT NOT NULL,
    magnitude DOUBLE PRECISION NOT NULL,
    occurred_at TIMESTAMPTZ NOT NULL
);
```

`event_id` jako klucz glowny pilnuje, zeby to samo zdarzenie nie zajelo dwoch wierszy. `TIMESTAMPTZ` przechowuje punkt w czasie; DBeaver moze wyswietlic te sama chwile w lokalnej strefie zamiast w UTC.

Utworz `.env` obok `main.py` w nowym projekcie. Nazwe bazy i inne dane wez ze swojego polaczenia w DBeaverze. W przykladzie `DB_PASSWORD` pozostaje puste: wpisz swoje haslo, jesli polaczenie go wymaga. Dodaj `.env` do `.gitignore`.

```dotenv
DB_HOST=localhost
DB_PORT=5432
DB_NAME=nasa_events_lab
DB_USER=postgres
DB_PASSWORD=
```

Plik `config.py`:

```python
from dataclasses import dataclass, field
from pathlib import Path

from dotenv import dotenv_values


@dataclass(frozen=True)
class DatabaseConfig:
    host: str
    port: int
    dbname: str
    user: str
    password: str = field(repr=False)


def load_database_config() -> DatabaseConfig:
    env_path = Path(__file__).with_name(".env")
    if not env_path.is_file():
        raise FileNotFoundError(f"Missing configuration: {env_path}")

    settings = dotenv_values(env_path, interpolate=False)
    dbname = settings.get("DB_NAME")
    if not dbname:
        raise ValueError("DB_NAME is required in .env")

    return DatabaseConfig(
        host=settings.get("DB_HOST") or "localhost",
        port=int(settings.get("DB_PORT") or "5432"),
        dbname=dbname,
        user=settings.get("DB_USER") or "postgres",
        password=settings.get("DB_PASSWORD") or "",
    )
```

`.env` trzyma dane zalezne od komputera, a `DatabaseConfig` przenosi je razem do miejsca, ktore otwiera polaczenie. Szukamy `.env` obok `config.py`, niezaleznie od tego, skad uruchomiono polecenie. `field(repr=False)` nie pokazuje hasla w reprezentacji obiektu; nie szyfruje go.

## 4. Zapis jednej partii i transakcja

Plik `database.py`:

```python
import psycopg

from config import DatabaseConfig
from transformations import Earthquake


UPSERT_EARTHQUAKE = """
INSERT INTO usgs.earthquakes (event_id, place, magnitude, occurred_at)
VALUES (%s, %s, %s, %s)
ON CONFLICT (event_id) DO UPDATE SET
    place = EXCLUDED.place,
    magnitude = EXCLUDED.magnitude,
    occurred_at = EXCLUDED.occurred_at;
"""


def open_connection(config: DatabaseConfig):
    return psycopg.connect(
        host=config.host,
        port=config.port,
        dbname=config.dbname,
        user=config.user,
        password=config.password,
        connect_timeout=5,
        autocommit=True,
    )


def load_batch(connection, earthquakes: list[Earthquake]) -> int:
    if not earthquakes:
        return 0

    rows = [
        (event.event_id, event.place, event.magnitude, event.occurred_at)
        for event in earthquakes
    ]

    with connection.transaction():
        with connection.cursor() as cursor:
            cursor.executemany(UPSERT_EARTHQUAKE, rows)

    return len(rows)
```

1. Z kazdego obiektu skladamy krotke w kolejnosci kolumn z `INSERT`. `%s` to miejsce na wartosc przekazywana osobno przez Psycopg. Nie wstawiamy wartosci do SQL przez f-string.
2. `executemany()` wykonuje ten sam SQL dla kolejnych krotek. To nie musi byc jeden wielowierszowy `INSERT`. **To zakres `with connection.transaction():` sprawia, ze wszystkie zapisy w tej partii sa jedna transakcja.** `autocommit=True` zapobiega otwieraniu niejawnych transakcji poza tym blokiem; wewnatrz bloku partie nadal zatwierdzamy w calosci.
3. Gdy blok konczy sie poprawnie, baza robi `COMMIT`. Gdy np. trzeci z pieciu zapisow zglasza blad, baza robi `ROLLBACK` dla wszystkich zapisow z tego bloku. Nie cofamy wczesniej zatwierdzonych partii. Walidacja w Pythonie jest przed transakcja: wadliwy rekord z API moze odpasc, a pozostale poprawne rekordy trafia do zapisu razem.
4. `ON CONFLICT ... DO UPDATE` oznacza: nowe ID wstaw, istniejace zaktualizuj wartosciami z `EXCLUDED` (czyli z wiersza, ktory probowalismy wstawic). Ponowne przetworzenie tych samych ID nie dubluje danych. `len(rows)` liczy pomyslnie obsluzone rekordy, zarowno wstawienia, jak i aktualizacje. To nie jest liczba nowych wierszy.

Na chwile zastap caly `main.py` ponizszym kodem, zeby zapisac tylko pierwsza strone, zanim dodamy petle:

```python
from config import load_database_config
from database import load_batch, open_connection
from ingestion import fetch_page
from transformations import transform_page


def main() -> None:
    features = fetch_page(offset=1)
    clean, rejected = transform_page(features, offset=1)
    with open_connection(load_database_config()) as connection:
        saved = load_batch(connection, clean)
    print(f"Obsluzono w bazie: {saved}, odrzucono: {len(rejected)}")


if __name__ == "__main__":
    main()
```

Po `python main.py` sprawdz w DBeaverze:

```sql
SELECT event_id, place, magnitude, occurred_at
FROM usgs.earthquakes
ORDER BY occurred_at DESC, event_id;
```

Jesli tabela byla pusta, przy pieciu poprawnych rekordach zobaczysz piec wierszy. Uruchom ten sam kod drugi raz: program znowu obsluzy piec rekordow, ale w tabeli nadal bedzie piec wierszy.

## 5. Cala petla: pobierz, przetworz, zatwierdz, przejdz dalej

Plik `pipeline.py`:

```python
from database import load_batch
from ingestion import BATCH_SIZE, fetch_page
from transformations import transform_page


def run_pipeline(connection) -> None:
    offset = 1
    page_number = 1
    total_fetched = 0
    total_saved = 0
    total_rejected = 0

    while True:
        features = fetch_page(offset)
        fetched = len(features)
        if fetched == 0:
            break

        clean, rejected = transform_page(features, offset)
        saved = load_batch(connection, clean)

        total_fetched += fetched
        total_saved += saved
        total_rejected += len(rejected)

        print(
            f"Partia {page_number} (offset={offset}): "
            f"pobrano={fetched}, obsluzono={saved}, odrzucono={len(rejected)}"
        )
        for reason in rejected:
            print(f"  {reason}")

        if fetched < BATCH_SIZE:
            break

        offset += BATCH_SIZE
        page_number += 1

    print(
        f"Razem: pobrano={total_fetched}, "
        f"obsluzono={total_saved}, odrzucono={total_rejected}"
    )
```

Docelowy `main.py`:

```python
from config import load_database_config
from database import open_connection
from pipeline import run_pipeline


def main() -> None:
    config = load_database_config()
    with open_connection(config) as connection:
        run_pipeline(connection)


if __name__ == "__main__":
    main()
```

`main.py` tylko czyta konfiguracje, otwiera jedno polaczenie na caly przebieg i uruchamia pipeline. Petla jest w `pipeline.py`. Kazda transakcja konczy sie w `load_batch` **przed** nastepnym zapytaniem HTTP. Jedno polaczenie i jedna transakcja to rozne rzeczy: przez to samo polaczenie mozemy wykonac kilka niezaleznych transakcji, a czekanie na API odbywa sie poza transakcja zapisu.

### Jak petla podejmuje decyzje?

| Odpowiedz API | Co robi petla? |
| --- | --- |
| Pusta strona | Konczy prace. Nie ma nic do transformacji ani zapisu. |
| 1-4 rekordy | Przetwarza i zapisuje ostatnia partie, potem konczy. |
| 5 rekordow | Przetwarza i zapisuje partie, potem pyta od nastepnej pozycji. |
| Blad HTTP, timeout albo zla struktura odpowiedzi | Przerywa przebieg. Nie oglasza sukcesu ani konca danych. |

Warunek konca sprawdza `fetched`, **nie** `len(clean)` ani `saved`. Jesli przyjdzie piec rekordow, a dwa odrzucimy, nadal przechodzimy z `offset=1` do `offset=6`. Gdy dokladnie piec rekordow odpowiada ostatniej stronie, nie wiemy jeszcze, ze to koniec: nastepne pobranie zwroci pusta strone i petla sie zatrzyma. Zatrzymanie po krotkiej stronie jest tutaj oparte na sposobie dzialania wyszukiwania w USGS; w innym API koniec moze byc oznaczony polem `next` lub tokenem.

`saved = load_batch(...)` wraca dopiero po pomyslnym zatwierdzeniu partii. Jesli zapis rzuci wyjatek, nie wypiszemy komunikatu o sukcesie tej partii i nie ruszymy z jej offsetu dalej. Po poprawieniu problemu mozemy uruchomic program od poczatku: `UPSERT` zabezpiecza przed duplikatami tych samych ID. To nie jest wznowienie od zapisanego checkpointu. Przy zmieniajacym sie katalogu paginacja offsetem moze pominac lub powtorzyc pozycje, jesli wyniki przesuna sie miedzy zapytaniami. Staly zakres historyczny ogranicza to ryzyko, ale nie oznacza niezmiennej migawki katalogu.

### Sprawdzenie calego przebiegu

Po przejsciu wszystkich krokow projekt ma taki uklad:

```text
earthquake_pipeline/
    .env
    .gitignore
    main.py
    config.py
    ingestion.py
    transformations.py
    database.py
    pipeline.py
```

Uruchom `python main.py`. Dla wybranego zakresu podczas sprawdzania katalogu otrzymalismy **5 + 5 + 2** poprawne rekordy. Wzor wyniku (USGS moze z czasem skorygowac katalog):

```text
Partia 1 (offset=1): pobrano=5, obsluzono=5, odrzucono=0
Partia 2 (offset=6): pobrano=5, obsluzono=5, odrzucono=0
Partia 3 (offset=11): pobrano=2, obsluzono=2, odrzucono=0
Razem: pobrano=12, obsluzono=12, odrzucono=0
```

```sql
SELECT COUNT(*) AS earthquakes_count
FROM usgs.earthquakes;
```

Na tabeli, do ktorej trafialy tylko rekordy z tego zakresu, oczekujemy 12 wierszy przy powyzszym wyniku. Uruchom ponownie z tymi samymi filtrami. Liczba rekordow obsluzonych przez SQL moze znowu wyniesc 12, ale liczba **wierszy w tabeli** nie powinna wzrosnac dla tych samych 12 ID.

## Zrodla

- [USGS Earthquake Catalog: parametry query, limit, offset i odpowiedz przy braku wynikow](https://earthquake.usgs.gov/fdsnws/event/1/)
- [USGS: struktura GeoJSON](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php)
- [Psycopg: jawne bloki transakcji](https://www.psycopg.org/psycopg3/docs/basic/transactions.html)
