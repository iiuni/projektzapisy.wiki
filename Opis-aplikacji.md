# Opis aplikacji

## `/apps/email_change`
Aplikacja która ma jedną odpowiedzialność: zmianę maila. Mozna sobie zobaczyć ten widok, jak się wejdzie w swoje konto i kliknie w "zmień adres email". Wygląda to jak albo jakiś plugin przekopiowany z internetu, albo jakiś kod potrzebny do odpalenia pluginu o nazwie "django-email-change". Raczej to pierwsze (czyli Copy-Paste'a), bo nie widzę w `requirements.txt` takiego czegoś.

## `/apps/enrollment`
Zapisy na zajęcia :) Są dwa podkatalogi:

* `courses` - Opisy dostępnych zajęć, grup, semestrów, sal zajęciowych, punktów ECTS, tagów
* `records` - Właściwe "zapisy", czyli połączenia między studentami a kursami, kolejki, przypięcia przedmiotów

## `/apps/grade`
Ocena zajęć. Dużo tabelek, ciężkawy kodzik. Brak testów jednostkowych. Są dwa podkatalogi:

* `polls` - Właściwa ocena zajęć, którą robi student po wygenerowaniu kluczy. Strona główna oceny zajęć też jest tutaj.
* `ticket_create` - Strony odpowiedzialne za generowanie klucza.

## `/apps/help`
Proste statyczne strony z pomocą. Brak jakiejkolwiek bazy danych.

## `/apps/news`
Aplikacja obsługująca aktualności na stronie. Trochę syfiasty kod, ale ma proste odpowiedzialności. Jest kilka testów jednostkowych.

## `/apps/notifications`
Zarządzanie tymi powiadomieniami mailowymi, które tak naprawdę nie działają. W `models.py` można znaleźć zahardkodowany spis tych powiadomień. Na pierwszy rzut oka wygląda że preferencje powiadomień są zapisywane w bazie. Są 3 templatki do maili, nie wiem czy są gdzieś używane, ale ile korzystam z zapisów, to nigdy nic takiego nie dostałem. Bardzo prosta aplikacja, łatwo będzie tu robić modyfikacje.

## `/apps/offer`
Aż cztery podaplikacje:
* `desiderata` - ???
* `preferences` - Tutaj chyba prowadzący wybierają w których przedmiotach są chętni uczestniczyć (np. prowadząc grupę ćwiczeniową, repetytorium), a w których nie. Tylko w tym katalogu są testy.
* `proposal` - Możliwość dawania propozycji przedmiotów dla nauczycieli.
* `vote` - Głosowanie, podsumowanie głosowania, znane nam z punktu widzenia studenta.

## `/apps/schedule`
Wydarzenia, rezerwacje, ogólnie cała zakładka "Sale". Brak testów.

## `/apps/statistics`
Różne statystyki i listy. Po wejściu na http://localhost:8002/statistics/ mamy pustą stronę i trzeba sobie wybrać coś z menu. Te widoki to nie tyle statystyki (spodziewałem się wykresików), co takie tabelki z różnymi zagregowanymi danymi. Uwaga, zakładka "Studenci" się ładuje bardzo długo, koło 2 minut nawet.

## `/apps/users`
Zarządzanie użytkownikami i innych różnymi wariantami: studentami, pracownikami, studentami zamawianymi, studentami zamawianymi z 2012. Nie wiedzieć czemu jest też tutaj coś co się nazywa "Program studiów", jest model do trzymania maili opiekunów studiów zamawianych oraz coś do trzymania czasów otwarcia T0.

## `/apps/utils`
2 klasy, typowy utils-śmietniczek. Jedna z nich ma jakiś związek z kalendarzem.