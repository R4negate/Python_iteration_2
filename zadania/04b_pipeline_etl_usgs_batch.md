# 04b. Zadanie: zbuduj ETL trzesien ziemi partiami po piec

Zbuduj w osobnym projekcie pipeline, ktory pobierze z USGS trzesienia ziemi z historycznego zakresu z [lekcji 04b](../teoria/04b_etl_usgs_postgresql_batch.md) i zapisze je w `usgs.earthquakes`. Nie modyfikuj projektu NASA i nie pobieraj calego wyniku naraz.

1. Pobierz jedna strone, wypisz liczbe rekordow i pierwsze ID. Sprawdz, czy offset 6 zwraca inna strone niz offset 1.
2. Przeksztalc `id`, `place`, `mag` i czas w milisekundach do modelu z data w UTC. Odrzuc bledny rekord z podaniem jego pozycji. Pozostale rekordy z tej samej strony nadal przetworz.
3. W tej samej bazie co w lekcji 04 utworz osobny schemat i tabele dla USGS. Zapisz poprawne rekordy z jednej strony w jednej transakcji. Ponowny zapis tych samych ID ma aktualizowac rekordy, nie tworzyc duplikatow.
4. Dodaj petle pobierajaca po piec rekordow od pozycji 1, 6, 11 itd. Po zatwierdzeniu kazdej partii wypisz offset i liczbe rekordow pobranych, obsluzonych oraz odrzuconych. Skoncz po pustej albo niepelnej stronie. Blad pobierania lub zapisu ma przerwac przebieg.
5. Uruchom caly pipeline dwa razy i sprawdz liczbe wierszy w DBeaverze. Zweryfikuj tez, co sie dzieje po odrzuceniu jednego rekordu z pelnej strony: nastepny offset ma byc nadal o piec wiekszy.

**Dodatkowo:** parametr `minmagnitude` zamien na ustawienie projektu. Przeprowadz import dla innego zakresu tak, by zobaczyc strone z trzema albo czterema rekordami, oraz zakres bez wynikow. Nie traktuj bledu HTTP 500 jako pustej strony.
