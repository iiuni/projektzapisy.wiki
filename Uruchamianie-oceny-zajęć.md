## Wstęp
W obecnej wersji _Zapisów_ do uruchomienia oceny zajęć wymagane jest ręczne wygenerowanie ankiet dla wszystkich przedmiotów z danego semestru. Pozostałe czynności można wykonać z poziomu aplikacji.

## Instrukcja
1. Zatrzymać serwer
2. W katalogu _Zapisów_ uruchomić polecenie `python manage.py create_polls`, które wygeneruje ankiety dla przedmiotów
3. Ponownie uruchomić serwer
4. Z menu wybrać `Ocena zajęć`, a następnie z podmenu `Wygeneruj klucze`
5. Z podmenu wybrać `Otwórz ocenę`, a następnie wyłączyć ocenę zajęć z ubiegłego semestru
6. Z podmenu wybrać `Otwórz ocenę`, a następnie włączyć ocenę zajęć dla obecnego semestru