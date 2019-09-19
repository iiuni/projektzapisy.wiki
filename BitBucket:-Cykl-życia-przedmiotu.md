# Etapy życia przedmiotu

Propozycja przedmiotu (obiekt klasy `Proposal`) może występować w dowolnym z nastepujących stanów:
- Propozycja
- W ofercie
- Poddany pod głosowanie
- Archiwalny (wycofany z oferty)
- Szkic
Wszystkie stany są zdefiniowane w pliku `/apps/offer/proposal/models.py`.

## Propozycja
Przedmiot oznaczony jako propozycja powinien być widoczny tylko dla Administratora oraz opiekuna przedmiotu (osoby, która stworzyła propozycję).

Przedmiot na tym etapie jest w pełni edytowalny i musi zostać zaakceptowany przez Administratora, by mógł przejść dalej.

## W ofercie

Ten stan oznacza, że przedmiot został zaakceptowany i może zostanie poddany pod głosowanie.

## Poddany pod głosowanie

Przedmiot pojawi(a) się w głosowaniu.

## Archiwalny

Przedmiot się zdezaktualizował i administrator lub właściciel postanowił przenieść go do archiwum. Taki przedmiot nie będzie pojawiał się już jako zaakceptowany w następnych latach.