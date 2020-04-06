W tej notatce zebrane są opisy wykonywania poszczególnych czynności administracyjnych.

## Przygotowanie przed semestrem:
1) [Import planu](#import-planu)
2) [Import studentów z USOS](#import-danych-studentów-z-usos)
3) [Generowanie czasów T0](#generowanie-czasów-t0)
4) [Odświeżenie pomocniczej tabeli do limitu ECTS](#odświeżenie-pomocniczej-tabeli-do-limitu-ects)
5) [Wymiana certyfikatu SSL na nowy](#wymiana-certyfikatu-ssl-na-nowy)

## Import planu
Aby wykonać import planu należy uruchomić skrypt:
`./manage.py import_schedule url_assignments url_schedule`
Te url-e to odpowiednie linki z scheduler-a do przydziałów i ukończonego planu.

Zaleca się najpierw uruchomienie skryptu bez zapisywania danych poprzez użycie opcji `--dry-run`. Prawdopodobnie pojawią się błędy (brakujący prowadzący itd).

Po naprawieniu powyższych błędów, skrypt prawdopodobnie wysypie się z błędem:
CommandError: Course <jakiś kurs> does not exist! Check your input file.
Oznacza to, że edycje przedmiotów nie zostały utworzone. Można je utworzyć automatycznie opcją `--create_courses` (niestety nie działa ona z opcją `--dry-run`, zaleca się uruchomić to najpierw lokalnie).

Więcej pomocy:
`./manage.py import_schedule -h`

## Import danych studentów z USOS
Przed rozpoczęciem semestru trzeba zaimportować dane o studentach: uaktualnić punkty ECTS, informacje o zaliczonych L-kach oraz dodać nowych studentów.

Administrator USOS dostarcza plik csv w formacie:
`indeks|imie|nazwisko|email|bk_email|ects|program|etap|aisdL|numerycznaL|dyskretnaL`

Wystarczy tylko zmodyfikować ścieżkę do pliku csv w skrypcie `usosimport` (zmienna `IMPORT_FILE`) oraz uruchomić skrypt komendą `./manage.py runscript usosimport`. Aby uruchomić skrypt bez zapisywania zmian, trzeba zmodyfikować ustawić zmienną `DEBUG=TRUE` w skrypcie.

Skrypt najpierw zdezaktywuje wszystkich studentów, a następnie uaktualni informacje o każdym studencie z pliku oraz ponownie go aktywuje. Jeśli studenta nie było w SZ, a był na liście, utworzone zostanie dla niego konto.

## Generowanie czasów T0
`SELECT users_openingtimesview_refresh_for_semester(340);`
(liczba oznacza id semestru)

## Odświeżenie pomocniczej tabeli do limitu ECTS
`delete from courses_studentpointsview csp;`
`insert into courses_studentpointsview
SELECT * FROM student_course_points_unmaterialized scp;`
(może to potrwać kilka minut)

## Wymiana certyfikatu SSL na nowy
1. Znajdujesz w otrzymanym archiwum zip dwa pliki *.crt
1. Sklejasz w jeden plik: `cat nowy_certyfikat.crt posredni_certyfikat.crt >server.crt`
1. Jako admin skopiuj certyfikat: `sudo cat server.crt >/etc/nginx/cert/server.crt`
1. Restart nginx, by zaczął używać nowego certyfikatu `sudo systemctl restart nginx`