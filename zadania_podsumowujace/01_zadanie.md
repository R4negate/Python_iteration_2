# 01. Zadanie podsumowujace iteracje 1 i 2: rozliczenie zamowien

## Cel

Sklep otrzymal liste zamowien z kilku formularzy. Dane maja rozne typy, spacje, powtorzone ID i wadliwe pozycje. Zespol finansowy potrzebuje poprawnych zamowien jako obiektow Order oraz jednego slownika z raportem i odrzuceniami.

Zbuduj aplikacje, ktora:

1. Pobierze liste slownikow zapisana w kodzie.
2. Przetworzy zagniezdzone dane przez for, if, continue oraz male funkcje.
3. Oddzieli bledne rekordy i wykryje duplikaty.
4. Zamieni poprawne slowniki na liste obiektow klasy Order.
5. Wybierze oplacone zamowienia z krajow wskazanych w konfiguracji.
6. Zwroci slownik z podsumowaniem i wypisze go jako JSON.
7. Przejdzie testy i Ruffa, a nastepnie uruchomi sie w Dockerze z ta sama konfiguracja.

Nie uzywaj Pandas, Polars, Pydantic, API ani bazy danych. Nie przenos obliczen do comprehension, map lub filter: glowna transformacja i agregacje maja wykorzystywac jawne petle i warunki. Mozesz uzywac sorted, set, tuple, deepcopy i Decimal.

Nie trzeba dodawac API, retry, generatorow ani bazy tylko po to, aby odtworzyc kazda lekcje iteracji 2. To podsumowanie transformacji, funkcji, obiektow, konfiguracji, testow i uruchamiania aplikacji.

## 1. Jeden plik aplikacji, wiele funkcji

```text
orders_capstone/
    app.py
    tests/
        test_app.py
    .env
    .env.example
    .gitignore
    .dockerignore
    pyproject.toml
    uv.lock
    .python-version
    Dockerfile
    README.md
```

Cala logika aplikacji, klasa Order, konfiguracja i dane startowe maja znajdowac sie w app.py. Nie tworz osobnych models.py, transformations.py ani reporting.py. Testy i pliki narzedziowe sa oddzielne; ograniczenie jednego pliku dotyczy kodu aplikacji.

W app.py nie moze powstac jedna wielka funkcja. Kazda funkcja ma miec konkretne zadanie, przyjmowac potrzebne dane jako argumenty i zwracac wynik. Nie steruj przetwarzaniem przez globalne listy clean lub rejected.

Samo import app nie moze czytac .env, konfigurowac logowania, uruchamiac transformacji ani drukowac raportu.

## 2. Dane wejsciowe

Umiesc ponizsze stale w app.py. Nie zmieniaj danych, nie poprawiaj bledow recznie i nie usuwaj rekordow przed uruchomieniem programu.

PRODUCT_CATALOG mapuje SKU na tuple (product_name, category). Wszystkie kwoty sa w PLN. Kraj klienta nie zmienia waluty.

```python
PRODUCT_CATALOG = {
    "BOOK": ("Python Handbook", "book"),
    "COURSE": ("Python Course", "course"),
    "TEMPLATE": ("ETL Template", "template"),
}

RAW_ORDERS = [
    {
        "order_id": " 1001 ",
        "status": " PAID ",
        "tags": " Promo, SQL, promo ",
        "customer": {"customer_id": "1", "name": " Anna Kowalska ", "country": " pl ", "email": " ANNA@EXAMPLE.COM "},
        "items": [
            {"sku": " book ", "quantity": "2", "unit_price": "19,90"},
            {"sku": "TEMPLATE", "quantity": 1, "unit_price": "10.00"},
        ],
    },
    {
        "order_id": 1002,
        "status": "paid",
        "tags": "python, promo",
        "customer": {"customer_id": 2, "name": "Ben Schmidt", "country": "de", "email": None},
        "items": [
            {"sku": "COURSE", "quantity": 1, "unit_price": "120.00"},
            {"sku": "BOOK", "quantity": "1", "unit_price": "20"},
            {"sku": " book ", "quantity": 2, "unit_price": "15.00"},
        ],
    },
    {
        "order_id": "1003",
        "status": " Pending ",
        "customer": {"customer_id": 1, "name": "Anna Kowalska", "country": "PL", "email": "anna@example.com"},
        "items": [
            {"sku": "COURSE", "quantity": "1", "unit_price": "120"},
        ],
    },
    {
        "order_id": 1004,
        "status": "paid",
        "tags": None,
        "customer": {"customer_id": 3, "name": " Ola Lis ", "email": ""},
        "items": [
            {"sku": "BOOK", "quantity": "1", "unit_price": "0"},
        ],
    },
    {
        "order_id": "1005",
        "status": "cancelled",
        "tags": "",
        "customer": {"customer_id": 4, "name": "Camille Martin", "country": "FR", "email": "camille@example.com"},
        "items": [
            {"sku": "TEMPLATE", "quantity": 2, "unit_price": "10"},
        ],
    },
    {
        "order_id": 1006,
        "status": "paid",
        "tags": "python",
        "customer": {"customer_id": 4, "name": "Camille Martin", "country": "fr", "email": "camille@example.com"},
        "items": [
            {"sku": "COURSE", "quantity": "2", "unit_price": "100"},
        ],
    },
    {
        "order_id": "1007",
        "status": "paid",
        "tags": "books",
        "customer": {"customer_id": 5, "name": "Carlos Ruiz", "country": " es ", "email": ""},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": "25"},
        ],
    },
    {
        "order_id": 1008,
        "status": "paid",
        "tags": "promo, templates",
        "customer": {"customer_id": "6", "name": " Marta Klein ", "country": " DE "},
        "items": [
            {"sku": " template ", "quantity": "3", "unit_price": "12,50"},
        ],
    },
    {
        "order_id": "1009",
        "status": "paid",
        "tags": "books",
        "customer": {"customer_id": 1, "name": "Anna Kowalska", "country": "PL", "email": "anna@example.com"},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": "50"},
        ],
    },
    {
        "order_id": 1010,
        "status": "paid",
        "tags": " free, FREE ",
        "customer": {"customer_id": 7, "name": "Jacek Nowak", "country": "   ", "email": None},
        "items": [
            {"sku": "TEMPLATE", "quantity": 1, "unit_price": "0.00"},
        ],
    },
    {
        "order_id": 1011,
        "status": "refunded",
        "tags": "books",
        "customer": {"customer_id": 8, "name": "Ewa Mazur", "country": "PL", "email": None},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": "10"},
        ],
    },
    {
        "order_id": 1012,
        "status": "paid",
        "tags": "books",
        "customer": {"customer_id": 0, "name": "Jan Nowak", "country": "PL", "email": None},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": "10"},
        ],
    },
    {
        "order_id": 1013,
        "status": "paid",
        "tags": "books",
        "customer": {"customer_id": 9, "name": "Adam Lis", "country": "DE", "email": None},
        "items": [
            {"sku": "BOOK", "quantity": 0, "unit_price": "10"},
        ],
    },
    {
        "order_id": 1014,
        "status": "paid",
        "tags": "books",
        "customer": {"customer_id": 10, "name": "Iga Maj", "country": "PL", "email": None},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": None},
        ],
    },
    {
        "order_id": 1015,
        "status": "paid",
        "tags": "promo",
        "customer": {"customer_id": 11, "name": "Piotr Kot", "country": "PL", "email": None},
        "items": [
            {"sku": "GHOST", "quantity": 1, "unit_price": "10"},
        ],
    },
    {
        "order_id": 1016,
        "status": "paid",
        "tags": "books",
        "customer": {"customer_id": 12, "name": "Ala Nowak", "country": "FR", "email": None},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": "1.001"},
        ],
    },
    {
        "order_id": "001001",
        "status": "paid",
        "tags": "duplicate",
        "customer": {"customer_id": 1, "name": "Anna Kowalska", "country": "PL", "email": "anna@example.com"},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": "10"},
        ],
    },
    {
        "order_id": "1002",
        "status": "   ",
        "tags": "promo",
        "customer": {"customer_id": 2, "name": "Ben Schmidt", "country": "DE", "email": None},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": "bad"},
        ],
    },
    {
        "order_id": 1019,
        "status": "paid",
        "tags": ["promo"],
        "customer": {"customer_id": 13, "name": "Ula Maj", "country": "PL", "email": None},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": "10"},
        ],
    },
    {
        "status": "paid",
        "tags": "books",
        "customer": {"customer_id": 14, "name": "Olek Lis", "country": "PL", "email": None},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": "10"},
        ],
    },
    {
        "order_id": 1021,
        "status": "paid",
        "tags": "promo",
        "customer": {"customer_id": 15, "name": "Kasia Nowak", "country": "DE", "email": None},
        "items": [
            {"sku": "TEMPLATE", "quantity": 1, "unit_price": "10"},
            {"sku": "BOOK", "quantity": True, "unit_price": "20"},
        ],
    },
    {
        "order_id": 1022,
        "status": "paid",
        "tags": "books",
        "customer": {"customer_id": 16, "name": "Marek Maj", "country": "PL", "email": None},
        "items": [
            {"sku": "BOOK", "quantity": 1, "unit_price": "NaN"},
        ],
    },
]
```

## 3. Reguly normalizacji i walidacji

### Identyfikatory

order_id i customer_id sa wymagane. Dopuszczamy int, ale nie bool, albo tekst zawierajacy po oczyszczeniu tylko cyfry ASCII 0-9. Wynik to int z zakresu 1..1_000_000_000.

Tekst "001001" i liczba 1001 oznaczaja w tym zadaniu ten sam identyfikator. Nie przyjmuj float, tekstu z plusem, pustej wartosci ani cyfr spoza ASCII.

### Status

Status jest wymaganym stringiem. Usun brzegowe biale znaki i zamien litery na male. Dopuszczaj tylko paid, pending i cancelled. Nowy status, pusty tekst, None lub inny typ sa bledem; nie traktuj ich jak pending.

### Klient

customer musi byc slownikiem. Wymaga poprawnego customer_id i niepustego name typu str. Nazwe oczysc z brzegowych bialych znakow, ale nie zmieniaj wielkosci liter.

country i email sa opcjonalnymi stringami albo None:

- Kraj oczysc i zapisz wielkimi literami. Brak, None i pusty tekst daja UNKNOWN.
- W tym zadaniu obslugiwane kraje to PL, DE, FR, ES i UNKNOWN. Inny kod jest bledem danych klienta.
- Email oczysc i zapisz malymi literami. Brak, None i pusty tekst daja None. Nie wymagamy sprawdzania formatu adresu.
- Wartosci innego typu, np. country=123, sa bledem, a nie napisem "123".

### Pozycje zamowienia

items musi byc niepusta lista slownikow. Dla kazdej pozycji:

- sku to wymagany string: strip, wielkie litery i dopasowanie do PRODUCT_CATALOG.
- quantity to int, nie bool, albo tekst z cyframi ASCII po oczyszczeniu. Wynik to int z zakresu 1..1000.
- unit_price to wymagany niepusty string. Usun brzegowe biale znaki. Dopuszczamy cyfry ASCII i co najwyzej jedna kropke lub przecinek, z co najmniej jedna cyfra przed separatorem i po nim, jesli wystepuje; bez separatorow tysiecy, znakow plus/minus i notacji wykladniczej.
- Cena musi byc skonczona, nieujemna, nie wieksza niz 1_000_000 PLN i dajaca sie przedstawic dokladnie w groszach. "1.000" oznacza poprawne 1 PLN, ale "1.001" ma niedozwolony ulamek grosza.
- Zamien cene przez Decimal na unit_price_grosze typu int. Nie korzystaj z float i nie zaokraglaj wadliwych kwot do poprawnych.
- Dolacz product_name i category z katalogu oraz policz line_total_grosze = quantity * unit_price_grosze.

Kazda oczyszczona pozycja ma pola sku, product_name, category, quantity, unit_price_grosze i line_total_grosze.

Jesli jedna pozycja jest bledna, odrzuc cale zamowienie. Wczesniejsze poprawne pozycje takiego zamowienia nie moga trafic do raportow.

Ten sam SKU moze wystapic kilka razy, takze z rozna cena. Zachowaj osobne pozycje; nie sumuj ilosci i nie wybieraj arbitralnie jednej ceny.

### Tagi

tags jest opcjonalnym stringiem albo None. Podziel tekst po przecinku, oczysc elementy, zapisz malymi literami, usun puste elementy i powtorzenia. Wynik to posortowana tuple unikalnych tagow.

Brak, None i pusty tekst daja pusta tuple. Lista, liczba albo inny typ sa bledem, nie alternatywnym formatem.

## 4. Kolejnosc sprawdzen i odrzucenia

Sprawdzaj zamowienie w tej kolejnosci:

| Krok | Kod reason przy niepowodzeniu |
| --- | --- |
| order_id | invalid_id |
| status | invalid_status |
| customer i jego pola | invalid_customer |
| items i wszystkie pozycje | invalid_items |
| tags | invalid_tags |

Zachowaj tylko pierwsza przyczyne na rekord. W items sprawdzaj pozycje w kolejnosci wejsciowej. detail ma wskazywac problematyczne pole, np. items[1].quantity; nie wymagamy jednego dokladnego zdania komunikatu.

Dopiero po tych sprawdzeniach wykryj powtarzajace sie znormalizowane order_id wsrod poprawnych kandydatow. Odrzuc wszystkie wystapienia takiego ID, rowniez pierwsze, z reason duplicate_id.

Wadliwy rekord nie rezerwuje ID. Przykladowo blad statusu ma pierwszenstwo przed bledem ceny, a niepoprawne ponowne przeslanie 1002 nie moze usunac jedynego poprawnego 1002.

Kazdy odrzut ma postac:

```python
{
    "record_number": 18,
    "raw": {},  # tutaj pelna, niezalezna kopia oryginalnego rekordu
    "reason": "invalid_status",
    "detail": "status: empty text",
}
```

record_number to pozycja w liscie liczona od 1, nie order_id. Odrzuty sortuj po record_number. Nie gub pierwszego duplikatu ani czesci oryginalnych pol.

Sposob przekazywania kodu bledu wewnatrz funkcji jest dowolny. Mozesz uzyc wlasnego wyjatku dziedziczacego po ValueError, ale wynikowe reason musza pochodzic z podanej listy. Nie przechwytuj dowolnego bledu programistycznego jako wadliwego rekordu.

## 5. Od slownikow do obiektow Order

Najpierw przygotuj liste nowych, oczyszczonych slownikow. Potem osobna funkcja ma zamienic je na liste obiektow Order, w tej samej kolejnosci.

Napisz klase recznie, z __init__ i self. Nie uzywaj @dataclass dla Order. Klasa ma przechowywac:

- order_id, customer_id, customer_name, email, country i status;
- wlasna liste oczyszczonych items, bez wspoldzielenia mutowalnych pozycji z wejsciem;
- tags jako tuple.

Dodaj metody:

| Metoda | Wynik |
| --- | --- |
| is_paid() | bool zalezne od statusu |
| get_total_grosze() | suma line_total_grosze wszystkich pozycji |
| get_units_count() | suma quantity wszystkich pozycji |
| is_high_value(threshold_grosze) | czy laczna kwota >= prog |
| to_dict() | dane zamowienia, pozycje, tagi jako liste i obie obliczone sumy |
| __repr__() | czytelny tekst z ID, statusem i laczna kwota, bez emaila |

to_dict ma zwracac niezalezna reprezentacje: zmiana listy pozycji w zwroconym slowniku nie moze zmienic obiektu.

Order otrzymuje juz oczyszczone dane. Walidacje surowych pol trzymaj w funkcjach. Nie tworz niezaleznych, sprzecznych regul czyszczenia w kilku miejscach.

## 6. Konfiguracja .env

Przykladowy .env oraz .env.example:

```dotenv
REPORT_COUNTRIES=PL,DE,UNKNOWN
HIGH_VALUE_THRESHOLD_GROSZE=10000
LOG_LEVEL=INFO
```

Konfiguracja opisuje raport, nie poprawnosc danych. Poprawne paid z FR lub ES pozostaje poprawnym obiektem, nawet gdy ten kraj nie nalezy do REPORT_COUNTRIES.

Wymagania:

- REPORT_COUNTRIES: niepusta lista obslugiwanych krajow oddzielonych przecinkiem. Oczysc kody do wielkich liter, usun duplikaty, ale odrzuc puste elementy i nieznane kody.
- HIGH_VALUE_THRESHOLD_GROSZE: tekst z cyframi ASCII reprezentujacy nieujemny int. Zero jest prawdziwym progiem, nie brakiem konfiguracji.
- LOG_LEVEL: po oczyszczeniu jeden z DEBUG, INFO, WARNING, ERROR, CRITICAL.
- Brak lub pusta wartosc ktorejkolwiek zmiennej ma zatrzymac uruchomienie. Nie dodawaj ukrytych wartosci domyslnych.

Odczytaj opcjonalny plik .env obok app.py przez python-dotenv, bez interpolacji wartosci. Nastepnie nadpisz trzy znane ustawienia wartosciami o tych samych nazwach z os.environ, jesli tam wystepuja. Nawet pusta wartosc ze srodowiska ma pierwszenstwo i ma byc bledem.

Dzieki temu lokalnie mozemy korzystac z .env, a w Dockerze z wstrzyknietych zmiennych, bez pliku w obrazie. Brak .env jest dopuszczalny tylko wtedy, gdy komplet poprawnych ustawien pochodzi ze srodowiska.

Zamien ustawienia na obiekt konfiguracji, np. zamrozona dataclass. Oddziel odczyt pliku i srodowiska od funkcji sprawdzajacej przekazany slownik ustawien. Pozostale zmienne srodowiskowe, np. PATH, nie sa konfiguracja tej aplikacji.

.env dodaj do .gitignore i .dockerignore; .env.example zachowaj w repozytorium.

## 7. Slownik podsumowania

Do raportow wybierz tylko poprawne obiekty o statusie paid i z krajem nalezacym do konfiguracji.

run_pipeline(raw_orders, catalog, config) ma zwrocic zwykly dict o kluczach:

```python
{
    "input_count": 0,
    "valid_count": 0,
    "rejected_count": 0,
    "selected_paid_count": 0,
    "excluded_valid_count": 0,
    "selected_paid_units": 0,
    "selected_paid_revenue_grosze": 0,
    "valid_order_ids": [],
    "selected_order_ids": [],
    "high_value_order_ids": [],
    "paid_by_country": {},
    "paid_by_product": {},
    "paid_orders_by_tag": {},
    "rejected": [],
}
```

To struktura, nie wynik dla dostarczonych danych.

Zasady:

- valid_count obejmuje wszystkie poprawne obiekty: paid, pending i cancelled, takze spoza wybranych krajow.
- excluded_valid_count = valid_count - selected_paid_count. Poprawny rekord poza raportem nie jest odrzuceniem.
- Trzy listy ID sortuj rosnaco. high_value_order_ids dotyczy tylko wybranych paid i progu >=.
- paid_by_country: kluczem jest kraj, wartoscia dict z orders_count, customers_count, units_sold i revenue_grosze. Klient liczony jest raz w danym kraju.
- paid_by_product: kluczem jest SKU, wartoscia dict z product_name, category, orders_count, units_sold i revenue_grosze.
- Produkt wystepujacy kilka razy w jednym zamowieniu ma zwiekszyc orders_count tylko raz, ale wszystkie ilosci i kwoty maja zostac zsumowane.
- paid_orders_by_tag: tag -> liczba wybranych zamowien z tym tagiem. Powtorzony tag w zamowieniu liczymy raz. To nie jest raport przychodu po tagach.
- Klucze trzech agregacji wstawiaj alfabetycznie. Tworz grupy tylko wtedy, gdy istnieje pasujace paid, rowniez zerowe.
- rejected to lista odrzucen z sekcji 4. Nie moze zawierac obiektow Order, set, Decimal ani wyjatkow.

Wszystkie kwoty w wyniku maja byc int w groszach. Caly wynik ma sie dac zapisac jako poprawny JSON. Nie zwracaj obiektow klas w raporcie.

Warunki kontrolne:

```text
input_count = valid_count + rejected_count
valid_count = selected_paid_count + excluded_valid_count
suma przychodow krajow = suma przychodow produktow = selected_paid_revenue_grosze
suma units_sold krajow = suma units_sold produktow = selected_paid_units
```

Kazdy record_number ma nalezec dokladnie raz do poprawnych albo odrzuconych rekordow. Sama zgodnosc licznikow nie wystarcza do wykazania braku utraty danych.

Dla wariantu bazowego bez nadpisan z terminala: 22 rekordy wejsciowe, 9 poprawnych, 13 odrzuconych; 5 wybranych paid za 25750 groszy.

## 8. Podzial na funkcje

Przykladowy podzial odpowiedzialnosci, nie rozwiazanie:

| Funkcja | Odpowiedzialnosc |
| --- | --- |
| ingest | niezalezna kopia danych startowych |
| load_config | odczyt .env i zmiennych srodowiskowych |
| config_from_settings | sprawdzenie przekazanego slownika ustawien |
| parse_positive_int | ID lub ilosc z jawnym limitem |
| parse_money_grosze | dokladna konwersja pojedynczej ceny |
| normalize_customer | klient |
| normalize_items | pozycje, katalog i kwoty pozycji |
| normalize_tags | tagi |
| normalize_order | jeden oczyszczony slownik, we wlasciwej kolejnosci kontroli |
| transform_orders | partia, odrzuty i duplikaty wsrod poprawnych kandydatow |
| build_orders | lista slownikow -> lista Order |
| select_paid_orders | wybor obiektow do raportu |
| summarize_by_country | agregacja krajow |
| summarize_by_product | agregacja produktow |
| summarize_by_tag | liczniki tagow |
| build_summary | slownik wynikowy |
| run_pipeline | zlozenie etapow, bez czytania .env i bez drukowania |
| configure_logging | logowanie na stderr |
| main | konfiguracja, uruchomienie, wypisanie JSON i kod zakonczenia |

Nazwy poza run_pipeline mozesz zmienic lub rozbic funkcje na mniejsze. Nie ukrywaj calego zadania w jednym helperze. Funkcje obliczeniowe nie maja samodzielnie czytac konfiguracji ani wypisywac wynikow.

main ma wypisac jeden dokument JSON na stdout. Logi kieruj na stderr. Loguj start, liczniki i koniec, ale nie cale rekordy, emaile ani zawartosc .env.

Poprawne wykonanie, nawet przy odrzuconych rekordach, ma kod 0. Blad konfiguracji daje 2 i brak raportu JSON. Nieoczekiwany blad przetwarzania daje 1 i widoczna informacje o bledzie, nie raport udajacy sukces.

## 9. Testy: kazda funkcja i kazda metoda

Kazda wlasna funkcja i metoda ma miec test zachowania; dotyczy to takze konfiguracji, konstruktora, metod Order, main oraz funkcji prezentacji lub logowania, jesli je wydzielisz.

Uzyj pytest, parametryzacji i malych fixture. Testy nie maja uruchamiac Dockera ani korzystac z internetu. Przygotowuj wlasne kopie danych; nie modyfikuj RAW_ORDERS.

Obowiazkowe przypadki:

- ID jako int i tekst, zera wiodace, brak, 0, bool, float i cyfry spoza ASCII.
- Ceny "0", "120,50", "1.000", "0.29", brak, pusty tekst, "bad", "NaN", "Infinity", ujemny zapis i "1.001".
- Ilosci na granicach 1 i 1000, poza zakresem oraz bool.
- Status paid po oczyszczeniu oraz nowy, pusty i brakujacy status.
- Kraj i email: brak, None, pusty tekst oraz niepoprawny typ; nieznany kraj.
- Powtorzone tagi, same puste elementy oraz tags jako lista.
- Bledna druga pozycja: cale zamowienie odrzucone, bez czesciowego przychodu.
- Ten sam SKU z kilkoma cenami: poprawna suma i jeden licznik zamowienia produktu.
- Dwa poprawne zamowienia z tym samym ID: odrzucenie obu.
- Wadliwy i poprawny rekord z tym samym ID: poprawny pozostaje.
- Poprawne pending/cancelled i paid spoza wybranych krajow nie sa odrzutami.
- Zerowe paid zwieksza licznik i tworzy grupe.
- Prog high value: ponizej, dokladnie na progu, powyzej oraz prog 0.
- Pusta partia, partia bez paid i partia samych odrzutow.
- Konfiguracja z .env, ze srodowiska, pierwszenstwo srodowiska, brak i puste ustawienie.
- Nieznany kraj raportu, pusty element listy krajow, nieznany poziom logow.
- Obiekty i to_dict nie wspoldziela mutowalnych pozycji; wejscie jest niezmienione.
- Pelny wynik dla 22 rekordow oraz dokladne numery odrzutow i powody, nie tylko suma pieniedzy.
- Import app bez skutkow ubocznych, main z sukcesem, bledem konfiguracji i bledem przetwarzania.
- Dwa uruchomienia z tym samym wejsciem zwracaja ten sam wynik, bez narastajacych licznikow.

Przy testach konfiguracji ustawiaj i usuwaj tylko trzy zmienne tej aplikacji, nie cale os.environ. Wykorzystaj tmp_path i monkeypatch. Oczekiwania raportu zapisz niezaleznie od testowanych funkcji.

Pokaz raport coverage dla app.py, takze galezie. Wymagamy co najmniej 90% lacznego pokrycia raportowanego przez ponizsze polecenie (linie i galezie) oraz testow wszystkich wlasnych funkcji i metod; sam procent nie zastapi sprawdzenia regul biznesowych.

## 10. Srodowisko, Ruff i uruchomienie lokalne

Wybieramy uv, zgodnie z lekcja 08 iteracji 2. Uzyj Pythona 3.12 i zakresu projektu >=3.12,<3.13. W nowym katalogu przygotuj opis, lock i zaleznosci:

```powershell
uv init --bare --python 3.12
uv python pin 3.12
uv add python-dotenv
uv add --dev pytest pytest-cov ruff
uv sync --locked
```

W pyproject.toml ustaw requires-python w sekcji project i dodaj:

```toml
[tool.ruff]
target-version = "py312"
line-length = 88

[tool.ruff.lint]
select = ["E4", "E7", "E9", "F"]
```

Kontrole:

```powershell
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked python -m pytest -q --cov=app --cov-branch --cov-report=term-missing --cov-fail-under=90
uv run --locked python app.py
```

Nie ukrywaj problemow przez noqa, skip lub wylaczenie kontroli dla app.py. Formatowanie mozna wykonac przez ruff format ., a potem ponownie uruchomic testy.

## 11. Docker: zbuduj i naprawde uruchom

Napisz Dockerfile z etapem runtime:

- Python 3.12 i uv z jawnym wersjonowanym tagiem, jak w lekcji 08.
- WORKDIR /app.
- Instalacja zaleznosci z uv.lock, bez grupy dev i bez kopiowania lokalnej .venv.
- Kopiowanie app.py; bez .env i danych z cudzych cwiczen.
- Uruchomienie app.py interpreterem /app/.venv/bin/python.
- Proces aplikacji jako nieuprzywilejowany uzytkownik, np. USER 10001:10001. Nie potrzebuje zapisu do katalogu z kodem, bo wynik wyswietla w konsoli.

W .dockerignore wyklucz .env, .env.*, .venv, .git, cache, raporty coverage i testy. Samego .gitignore Docker nie traktuje jako listy wykluczen.

Nie ustawiaj trzech wymaganych wartosci konfiguracji na stale w Dockerfile. Obraz bez przekazanej konfiguracji ma odmowic pracy, a nie skorzystac z zaszytych ustawien.

Z uruchomionym silnikiem Docker:

```powershell
docker build --target runtime -t orders-capstone .
docker run --rm --network none --env-file .env orders-capstone
```

--env-file przekazuje zmienne do procesu w kontenerze; nie kopiuje pliku .env do obrazu. --network none pokazuje, ze aplikacja z danymi w kodzie nie potrzebuje sieci podczas wykonania. Budowanie i pobranie zaleznosci moga jej potrzebowac.

Wykonaj tez:

```powershell
docker run --rm --network none --env-file .env -e HIGH_VALUE_THRESHOLD_GROSZE=0 orders-capstone
docker run --rm --network none --env-file .env -e REPORT_COUNTRIES=XX orders-capstone
docker run --rm --network none orders-capstone
```

Pierwsza proba ma uwzglednic w high_value_order_ids wszystkie wybrane paid, takze zerowe. Dwie kolejne maja zakonczyc sie kodem 2 i bez JSON na stdout. Nie przerabiaj obrazu, aby zmienic prog raportu.

Samo docker build nie oznacza wykonanego zadania. Porownaj sparsowany JSON z poprawnego uruchomienia lokalnego i z kontenera. Logi na stderr nie sa czescia dokumentu JSON.

## 12. Co oddac

- app.py: jedyny modul aplikacji, z danymi, funkcjami i Order.
- Testy wszystkich funkcji i metod oraz wynik pytest i coverage.
- pyproject.toml, uv.lock, .python-version.
- Dockerfile, .dockerignore, .gitignore i .env.example; bez prywatnego .env w repozytorium.
- README z instrukcja przygotowania ustawien, testow i uruchomienia.
- Wynik Ruffa, lokalny JSON i JSON z rzeczywistego uruchomienia kontenera.
- Wyniki prob progu 0 i blednej konfiguracji wraz z kodami zakonczenia.

Dane, kwoty i warunki to czesc zadania. Nie zmieniaj ich po to, aby uzyskac oczekiwane liczniki.
