# Mało znane fakty: coś już jest zaimplementowane

Bazowa funkcjonalność istnieje już od PR #1015, ale na produkcji jej nie widać, bo… model `CompletedCourses`, o który się ona opiera, jest w produkcyjnej bazie pusty. Żeby przekonać się, jak miało to w zamyśle wyglądać, możemy w wersji deweloperskiej uruchomić SQL-owy `INSERT` dostępny na [SKOSie](https://skos.ii.uni.wroc.pl/course/view.php?id=510) (por. [[Łączenie się z serwerem bazy danych środowiska deweloperskiego]]), po czym dla niektórych użytkowników będzie wyświetlać się taki oto dodatkowy wiersz w dziale "Moje studia" podstrony "Moje konto":

![image](https://user-images.githubusercontent.com/16328696/231730673-027ec06c-1bf5-43d7-83b9-8ee041c55adf.png)

Chcemy (znacznie) rozwinąć tę funkcjonalność, przy czym będzie się ona opierać między innymi również na modelu `CompletedCourses`, więc ww. `INSERT` będzie bardzo przydatny także przy dalszych pracach.

# Co (z grubsza) chcemy osiągnąć

Po pierwsze, w wersji produkcyjnej muszą zacząć się pojawiać dane w modelu `CompletedCourses`, ale to nie jest kwestia związana z kodem aplikacji – z wyjątkiem tego, że REST API tego modelu było błędnie zaprojektowane; jest już na to poprawka i jeśli okaże się dobra, to w tej sprawie raczej nie mamy więcej do roboty.

Po drugie, chcemy **jakoś** zakodować wymagania zawarte w programach studiów, a przynajmniej ich istotną część.

Po trzecie, na podstawie danych z modelu oraz zakodowanych wymagań, chcemy prezentować informacje, które wymagania są już spełnione, a które nie, i ile jeszcze do tego brakuje.

Obecne prace są w _branchu_ https://github.com/iiuni/projektzapisy/tree/create-my-studies-page. Poprzednie podejście do tematu #1178 (którego dotyczy strona Wiki [[Plik z wymaganiami studiów   wymagania.json]]) zostało wdrożone, ale chyba przedwcześnie – w pewnym momencie zaczęły pojawiać się nieoczywiste do zdiagnozowania wyjątki i m.in. dlatego zmiana została wycofana; tym niemniej niektóre pomysły być może można zaadaptować.

# Kodowanie programów

JSONs galore

# Prezentacja wymagań

TODO