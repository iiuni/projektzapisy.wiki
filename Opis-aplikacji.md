# Opis aplikacji

## `/apps/email_change`
Aplikacja która ma jedną odpowiedzialność: zmianę maila. Mozna sobie zobaczyć ten widok, jak się wejdzie w swoje konto i kliknie w "zmień adres email". Wygląda to jak albo jakiś plugin przekopiowany z internetu, albo jakiś kod potrzebny do odpalenia pluginu o nazwie "django-email-change". Raczej to pierwsze (czyli Copy-Paste'a), bo nie widzę w `requirements.txt` takiego czegoś.

## `/apps/enrollment`
Zapisy na zajęcia :) Są trzy podkatalogi:

* `courses` - Opisy dostępnych zajęć, grup, semestrów, sal zajęciowych, punktów ECTS, tagów.
* `records` - Właściwe "zapisy", czyli połączenia między studentami a kursami, kolejki, czasy otwarcia.
* `timetable` - Aplikacja odpowiedzialna za wyświetlanie planu zajęć i prototypu. Zdefiniowane są w niej przypięcia. _Gros_ aplikacji to JS z planem, prototypem i filtrami przedmiotów.

## `/apps/grade`
Ocena zajęć. Dużo tabelek, ciężkawy kodzik. Brak testów jednostkowych. Są dwa podkatalogi:

* `polls` - Właściwa ocena zajęć, którą robi student po wygenerowaniu kluczy. Strona główna oceny zajęć też jest tutaj.
* `ticket_create` - Strony odpowiedzialne za generowanie klucza.

## `/apps/help`
Proste statyczne strony z pomocą. Brak jakiejkolwiek bazy danych.

## `/apps/news`
Aplikacja obsługująca aktualności na stronie. Trochę syfiasty kod, ale ma proste odpowiedzialności. Jest kilka testów jednostkowych.

## `/apps/notifications`
Powiadomienia — zarówno te pod dzwoneczkiem, jak i wysyłane mailem. Powiadomienia każdego użytkownika są zapisane w bazie Redis. Maile są wysyłane asynchronicznie.

## `/apps/offer`
Aż cztery podaplikacje:
* `desiderata` - Pracownicy określają, w jakich dniach i godzinach są gotowi prowadzić zajęcia.
* `preferences` - Tutaj chyba prowadzący wybierają w których przedmiotach są chętni uczestniczyć (np. prowadząc grupę ćwiczeniową, repetytorium).
* `proposal` - Tu powstaje oferta dydaktyczna (propozycje przedmiotów, sylabusy).
* `vote` - Głosowanie, podsumowanie głosowania, korekta, znane nam z punktu widzenia studenta.

## `/apps/schedule`
Wydarzenia, rezerwacje, ogólnie cała zakładka "Sale". Brak testów.

## `/apps/schedulersync`
Aplikacja odpowiedzialna za importowanie planu zajęć z systemu, który go układa.

## `/apps/statistics`
Różne statystyki i listy. Te widoki to nie tyle statystyki (spodziewałem się wykresików), co takie tabelki z różnymi zagregowanymi danymi.

## `/apps/users`
Zarządzanie użytkownikami i innych różnymi wariantami: studentami, pracownikami. Nie wiedzieć czemu jest też tutaj coś co się nazywa "Program studiów".

## `/apps/utils`
2 klasy, typowy utils-śmietniczek. Jedna z nich ma jakiś związek z kalendarzem.