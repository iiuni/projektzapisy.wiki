pytania do Przemki:

1. **W panelu administratora jest możliwość import-u planu semestru z sekretariatu (screenshot import_planu.png). Czy to działa/kiedykolwiek działało?**  
_ODP: Wydaje mi się, że z raz zadziałało, ale ostatnio Maciek twierdził, że nie mam co próbować, bo i tak coś tam musi wygenerować/zrobić. Ten plik generalnie trafiał do mnie, trochę przerabiałam format i dopiero wtedy trafiał do sekretariatu do układania planu zajęć, bo cały czas coś się nie zgadzało z formatem. Jak będzie poprawiany, to odszukam swoje wnioski/uwagi ad. formatowanie - może wreszcie będzie to robione automatycznie._

2. **W ustawieniach głosowania jest za dużo dat odnośnie korekty. Rozumiem, że któraś z par dat jest niepotrzebna? Ale która? Rozumiesz coś z tego? (screenshot korekta.png)**  
_ODP: Niestety, nie wiem, jakie są ograniczenia w korektach - czy można ograniczyć studentom głosy tylko do przedmiotów z danego semestru. Jeśli tak, to ma sens odzielnie korekta zimowa i letnia. Jeśli nie, to pierwsza korekta jest praktycznie całoroczna, a druga letnia. Nie wiem, jak jest w rzeczywistości i czy nazwy odpowiadają wyżej opisanym domniemaniom._

3. **W jaki sposób dodawani są studenci pierwszego roku do systemu zapisów?**  
_ODP: Studentów pierwszego roku wgrywał Maciek. Dostawał od Michała Różańskiego chyba (czyli informatyka wydziałowego) plik z dziekanatu z nadanymi już numerami indeksów i zakładał konta. Nie wiem, czy kwestie ponownie rekrutujących się studentów rozstrzygał ręcznie.
Studentom 2-go stopnia czasami ręcznie wstawialiśmy ECTS-y, bo z definicji mieli 180 (lic) i 210 (inż.)
Nie wiem też w jakim trybie i kiedy "skreślał" studentów, tzn. ustawiał ich jako nieaktywnych. Wiem natomiast, że nie było z tym pospiechu i studenci dość długo nam "zalegali", ale nie było z tego tytułu kłopotów._

4. **Czy jest jakaś data, po której można uznać, że terminy grup się nie zmieniają? Chodzi o to, że teraz aby przedmioty pojawiały się w planie zajęć i zajętości sal w wydarzeniach administrator musi uruchomić specjalną komendę. Czy jednak dopuszczamy możliwość, że w trakcie semestru są jakieś zmiany?**  
_ODP: Niestety, do zmian w trakcie semestru może dochodzić. Można przyjąć, że po 2 tygodniach od rozpoczęcia zajęć jest to bardzo bardzo sporadyczne._

5. **Czy wiesz może dlaczego sale mają duplikaty z podkreśleniami, np. sala "110_". Wygląda na to, że odbywają się w nich zajęcia nawet w tym semestrze. Nie można ich jednak rezerwować w wydarzeniach. O co tutaj może chodzić?**  
_ODP: Nie wiem. Wydaje mi sie, że to pojawiło się w czasie uruchamiania modułu rezerwacji sal i Maciek coś mi wspominał, że jakieś duplikaty się porobiły. Generalnie ostatnio starałam się z tych numerów z podkreslnikami nie korzystać, ale nie wiem, jak Pani Ania. Więc generalnie nie wiem, czy można je wyrzucić ze sposu sal i nic się nie stanie._

6. **Ponawiam pytanie o to co zrobił Filip rok temu (kształtowanie oferty) Pamiętasz może czy z Twojej strony ta funkcjonalność jest dobrze zrobiona? (tj. czy Filip pokazywał Ci jak to działa i zostało to jakoś zaakceptowane)? Student się temu przyjrzał, zrobił demo: https://v.usetapes.com/azySy3EGq6 Wyłapał jakieś bugi i je naprawiał.**  
_ODP: Wtedy ją zaakceptowałam, ale ponieważ nie doszło do wrzucenia na serwer i przetestowania w czasie tworzenia oferty, wieć prawd. miałabym wiele uwag, ale do nich nie doszło. Sorry, ale nie mam notatek ze specyfikacji itp. Być może jest to w dokumentacji Filipa. Jeśli takowa jest, to może mi podeslij._

***

pytania do Maćka:
- hot fix (kolejki) (https://github.com/lewymati/projektzapisy/commit/d2175bac2b05abd80b7a65b8cd2f39e112411d59)
czy to nie powoduje, że po zamknięciu zapisów ludzie są wciągani z kolejki do grupy po tym jak zostaną ręcznie wypisani
- migracje - czy one działają na produkcji? czy możemy się ich bezpiecznie pozbyć.
- createTerms - naprawiliśmy (bez duplikatów), czy można to odpalać bezpiecznie na produkcji
- Czy były wykonywane migracje ręcznie (nie ma ich w repo) (np. oferta statusy 2,3->1)?
- czy można usunąć sale z podkreśleniami
- czy maile o T0 były automatyczne

***

pytania do ASm:

1. **Czy ktoś używa wiadomości pod wydarzeniami (sprawa maili)**  
Odpowiedź była niejasna - dla niektórych wydarzeń fajnie by było.