# Etapy życia przedmiotu

Przedmiot (obiekt klasy `CourseEntity`) może występować w dowolnym z nastepujących stanów:
- Propozycja
- Zaakceptowany
- Poddany pod głosowanie
- Prowadzony w tym semestrze
- Archiwalny
Wszystkie stany są zdefiniowane jako stałe w pliku `/apps/enrollment/courses/models/course.py`.

## Propozycja
Przedmiot oznaczony jako propozycja powinien być widoczny tylko dla Administratora, Właściciela przedmiotu (osoby, która stworzyła propozycję) oraz osób, które posiadają uprawnienia do edycji danej propozycji. Osoby te są wyznaczane przez Administratora i Właściciela przedmiotu.

Przedmiot na tym etapie jest w pełni edytowalny i musi zostać zaakceptowany przez Administratora, by mógł przejść dalej.

## Zaakceptowany

Ten stan oznacza, że przedmiot został zaakceptowany i może zostanie poddany pod głosowanie. Od tego momentu większości pól w formularzu edycji przedmiotu nie można już zmieniać. Właściwie zostawiamy tylko możliwość zmiany opisu.

## Poddany pod głosowanie

Przedmiot pojawi(a) się w głosowaniu.

Po zakończeniu semetru status przedmiotu powinien zostać zmieniony na zaakceptowany (obecnie jest to realizowane jako polecenie administracyjne).

## Prowadzony w tym semestrze

Przedmiot jest prowadzony w tym semestrze. Administrator ma możliwść ustalenia liczby i pojemności grup.

Po zakończeniu semetru status przedmiotu powinien zostać zmieniony na zaakceptowany.

## Archiwalny

Przedmiot się zdezaktualizował i Administrator postanowił przenieść go do archiwum. Taki przedmiot nie będzie pojawiał się już jako zaakceptowany w następnych latach.