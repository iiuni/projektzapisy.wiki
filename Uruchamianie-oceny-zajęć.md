## Wstęp
W obecnej wersji _Zapisów_ do uruchomienia oceny zajęć wymagane jest ręczne wygenerowanie ankiet dla wszystkich przedmiotów z danego semestru. Pozostałe czynności można wykonać z poziomu aplikacji.

## Instrukcja
1. Zatrzymać serwer (`service zapisy stop`)
2. W katalogu _Zapisów_ uruchomić polecenie `python manage.py create_polls`, które wygeneruje ankiety dla przedmiotów
3. Ponownie uruchomić serwer
4. Z menu wybrać `Ocena zajęć`, a następnie z podmenu `Wygeneruj klucze`
5. Z podmenu wybrać `Otwórz ocenę`, a następnie wyłączyć ocenę zajęć z ubiegłego semestru
6. Z podmenu wybrać `Otwórz ocenę`, a następnie włączyć ocenę zajęć dla obecnego semestru

Alternatywnie

1. ./manage.py create_polls
2. ./manage.py create_keys
3. Otworzyć ocenę w adminie

## Uwagi
Jeśli klucze zostaną wygenerowane więcej niż raz, nie będzie można ich pobrać! W takiej sytuacji należy usunąć powtórzone wpisy z bazy danych i wygenerować klucze ponownie. SQLe do usuwania tych wpisów:
```sql
delete from ticket_create_publickey where poll_id in (select poll_id from ticket_create_publickey group by (poll_id) having count(*) > 1);
delete from ticket_create_privatekey where poll_id in (select poll_id from ticket_create_privatekey group by (poll_id) having count(*) > 1);
```