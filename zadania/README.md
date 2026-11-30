# Zadania - Python iteration 2

Kazde zadanie konczy sie dzialajacym pipeline'em lub rozbudowa pipeline'u z poprzedniej lekcji. W plikach sa etapy pracy i sposob sprawdzenia wyniku, bez gotowego kodu.

Zadania 01 i 02 to osobne projekty z plikami. W zadaniach 03-09 rozwijasz jeden projekt `nasa_pipeline`. W zadaniu 10 wracasz do pipeline'u CSV z 01.

1. [Zbuduj pipeline zamowien z CSV](01_pipeline_csv.md)
2. [Zbuduj pipeline zagniezdzonych zamowien JSON](02_pipeline_json.md)
3. [Zbuduj pipeline pobierania danych z NASA](03_pipeline_api_nasa.md)
4. [Rozbuduj pobieranie do pelnego ETL](04_pipeline_etl_postgresql.md)
   - [04b. Zbuduj ETL USGS partiami po piec](04b_pipeline_etl_usgs_batch.md)
5. [Udostepnij wynik pipeline'u przez API](05_pipeline_api_fastapi.md)
6. [Dodaj logowanie do dzialajacego ETL](06_pipeline_logowanie.md)
7. [Zbuduj zestaw testow pipeline'u](07_pipeline_testy.md)
8. [Przygotuj pipeline do uruchomienia przez inna osobe](08_pipeline_narzedzia_docker.md)
9. [Rozbuduj pipeline o odporne pobieranie z NASA](09_pipeline_retry.md)
10. [Zbuduj pipeline CSV bez wczytywania wszystkiego naraz](10_pipeline_csv_strumieniowy.md)

## Podsumowanie iteracji 1 i 2

[Rozliczenie zamowien: listy slownikow, obiekty, testy i Docker](../zadania_podsumowujace/01_zadanie.md). Cala aplikacja w jednym app.py, 22 rekordy wejsciowe, wiele funkcji, raport dict, konfiguracja .env, pytest, Ruff i uruchomienie kontenera.

