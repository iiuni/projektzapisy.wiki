Tabela `courses_semester`, zawiera pole `records_closing`, które oznacza *najprawdopodobniej* koniec zapisów i `records_opening`, które oznacza datę w której student bez kompletnie żadnych bonusów (0 ECTS, bez oceny zajęć i głosów) zacznie swoje zapisy.

Widok `users_openingtimesview_unmaterialized` przedstawia o której mają się otworzyć zapisy na dany przedmiot dla danego studenta w danym semestrze:

```
fereol=# select * from users_openingtimesview_unmaterialized;
 course_id | student_id | semester_id |      opening_time      
-----------+------------+-------------+------------------------
      3508 |       1936 |         334 | 2016-02-21 21:00:00+00
      3507 |       1936 |         334 | 2016-02-21 21:00:00+00
      3506 |       1936 |         334 | 2016-02-21 21:00:00+00
      3505 |       1936 |         334 | 2016-02-21 21:00:00+00
      3504 |       1936 |         334 | 2016-02-21 21:00:00+00
      3503 |       1936 |         334 | 2016-02-21 21:00:00+00
      3502 |       1936 |         334 | 2016-02-21 21:00:00+00
```

Informacje o głosach bierzemy prosto z tabeli z głosami, bonus ECTS i oceny zajęć bierzemy z niezmaterializowanego widoku `users_minutes_bonus_view`. Widok `users_openingtimesview_unmaterialized` oblicza się długo (kilka sekund), więc te wszystkie triggery po prostu przerzucają dane z niezmaterializowanego widoku `users_openingtimesview_unmaterialized` do `users_openingtimesview`, a ta tabela odpowiada już bezpośrednio modelowi `OpeningTimesView` w aplikacji `enrollment`.

Dodatkowo, na początku łatwo się ztrollować bo w tabeli `users_student` jest pole `t0` i jest kilka metod które zajmują się obliczeniem tego pola, jednak są one używane w różnych miejscach. Pole `t0` jest używane przynajmniej w widoku kursu, nie szukałem gdzie dokładnie to jest w UI - pewnie po to, żeby zdecydować czy wyświetlić button do zapisania się, czy nie. Tabela `OpeningTimesView` jest używana przynajmniej do wyświetlenia naszych czasów zapisów na wszystkie przedmioty w naszym profilu.

Aby przetestować te wszystkie widoki, trzeba mieć najpierw jakiś semestr, który ma ciągle otwarte zapisy. Nie wiemy jeszcze dobrze jak tworzy się nowy semestr, więc zrobiłem po prostu
```
fereol=# UPDATE courses_semester SET records_closing = now() + interval '3 days' WHERE id = 334;
```
Które przedlużają trochę zapisy na letni semestr 2016 :)

### Ręczne odświeżenie danego semestru

```
fereol=> SELECT users_openingtimesview_refresh_for_semester(334);
```
gdzie `334` to identyfikator semestru z tabeli `courses_semester`.

Uwaga: *Dany semestr musi mieć ciągle otwarte zapisy!*