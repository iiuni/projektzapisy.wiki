W tej notatce zebrane są opisy wykonywania poszczególnych czynności administracyjnych.

## Import danych studentów z USOS
Przed rozpoczęciem semestru trzeba zaimportować dane o studentach: uaktualnić punkty ECTS, informacje o zaliczonych L-kach oraz dodać nowych studentów.

Administrator USOS dostarcza plik csv w formacie:
`indeks|imie|nazwisko|email|bk_email|ects|program|etap|aisdL|numerycznaL|dyskretnaL`

Wystarczy tylko zmodyfikować ścieżkę do pliku csv w skrypcie `usosimport` (zmienna `IMPORT_FILE`) oraz uruchomić skrypt komendą `./manage.py runscript usosimport --script-args deactivate save`. (uruchomienie bez argumentu deactivate oraz save uruchomi tylko tryb testowy, bez zapisywania zmian).

Skrypt najpierw zdezaktywuje wszystkich studentów, a następnie uaktualni informacje o każdym studencie z pliku oraz ponownie go aktywuje. Jeśli studenta nie było w SZ, a był na liście, utworzone zostanie dla niego konto.