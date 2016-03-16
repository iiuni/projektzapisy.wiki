# Opis aplikacji

## `/apps/email_change`
Aplikacja która ma jedną odpowiedzialność: zmianę maila. Mozna sobie zobaczyć ten widok, jak się wejdzie w swoje konto i kliknie w "zmień adres email". Wygląda to jak albo jakiś plugin przekopiowany z internetu, albo jakiś kod potrzebny do odpalenia pluginu o nazwie "django-email-change". Raczej to pierwsze (czyli Copy-Paste'a), bo nie widzę w `requirements.txt` takiego czegoś.

## `/apps/enrollment`
TBD

## `/apps/grade`
Ocena zajęć. Dużo tabelek, ciężkawy kodzik. Brak testów jednostkowych. Są dwa podkatalogi:

### `/apps/grade/polls`
Właściwa ocena zajęć, którą robi student po wygenerowaniu kluczy. Strona główna oceny zajęć też jest tutaj.

### `/apps/grade/ticket_create`
Strony odpowiedzialne za generowanie klucza.

## `/apps/help`
Proste statyczne strony z pomocą. Brak jakiejkolwiek bazy danych.

## `/apps/news`
Aplikacja obsługująca aktualności na stronie. Trochę syfiasty kod, ale ma proste odpowiedzialności. Jest kilka testów jednostkowych.

## `/apps/notifications`
Zarządzanie tymi powiadomieniami mailowymi, które tak naprawdę nie działają. W `models.py` można znaleźć zahardkodowany spis tych powiadomień. Na pierwszy rzut oka wygląda że preferencje powiadomień są zapisywane w bazie. Są 3 templatki do maili, nie wiem czy są gdzieś używane, ale ile korzystam z zapisów, to nigdy nic takiego nie dostałem. Bardzo prosta aplikacja, łatwo będzie tu robić modyfikacje.

## `/apps/offer`
TBD

## `/apps/schedule`
TBD

## `/apps/statistics`
TBD

## `/apps/users`
TBD

## `/apps/utils`
TBD