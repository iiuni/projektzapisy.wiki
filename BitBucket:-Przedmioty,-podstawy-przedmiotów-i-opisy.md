# Klasy

W aplikacji courses istnieją trzy klasy:
- Course
- CourseEntity
- CourseDescription

## CourseEntity

Nazwa polska: podstawa przedmiotu

Klasa zawiera informacje nt. przedmiotu takie jak: opis, właściciel czy etap w życiu przedmiotu.

## Course

Nazwa polska: przedmiot

Zawiera informacje dot. konkretnej instancji przedmiotu, np. AiSD prowadzone w semestrze letnim w roku 2013. W szczególności zawiera informację o tym, jaką liczbę godzin poświęcamy na poszczególne rodzaje zajęć (dokładniej, zawiera różnicę między rzeczywistą liczbą godzin, a liczbą godzin wymienioną w podstawie przedmiotu).

## CourseDescription

Nazwa polska: opis przedmiotu.

Klasa zawiera opis przedmiotu, jaki możemy zobaczyć w zapisach. Ponieważ opisy przedmitów mogą być edytowane będą one zorganizowane na zasadach podobnych do wiki, a każdy przedmiot (`Course`) wskazuje na właściwy sobie opis.

# Zależności między klasami

![](http://i.imgur.com/ZV07sET.jpg)

W każdym roku, w którym prowadzony jest przedmiot tworzona jest nowa instancja klasy Course (Przedmiot), która wskazuje na odpowiedni wiersz w tabeli CourseEntity (Podstawa przedmiotu) oraz na odpowiadający jej opis. Instancje z różnych lat mogą wskazywać na różne opisy.

CourseEntity ma wskaźniki na wszystkie powstałe dotąd CourseDescription (opis przedmiotu) dotyczące tego przedmiotu. Dzięki temu jest możliwe uporządkowanie opisów w stylu wiki.