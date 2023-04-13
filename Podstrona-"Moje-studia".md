# Mało znane fakty: coś już jest zaimplementowane

Bazowa funkcjonalność istnieje już od PR #1015, ale na produkcji jej nie widać, bo… model `CompletedCourses`, o który się ona opiera, jest w produkcyjnej bazie pusty. Żeby przekonać się, jak miało to w zamyśle wyglądać, możemy w wersji deweloperskiej uruchomić SQL-owy `INSERT` dostępny na [SKOSie](https://skos.ii.uni.wroc.pl/course/view.php?id=510) (por. [[Łączenie się z serwerem bazy danych środowiska deweloperskiego]]), po czym dla niektórych użytkowników będzie wyświetlać się taki oto dodatkowy wiersz w dziale "Moje studia" podstrony "Moje konto":

![image](https://user-images.githubusercontent.com/16328696/231730673-027ec06c-1bf5-43d7-83b9-8ee041c55adf.png)

Chcemy (znacznie) rozwinąć tę funkcjonalność, przy czym będzie się ona opierać między innymi również na modelu `CompletedCourses`, więc ww. `INSERT` będzie bardzo przydatny także przy dalszych pracach.

# Co (z grubsza) chcemy osiągnąć

Pokój na Bliskim Wschodzie