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

Dodatkowo, na początku łatwo się ztrollować bo w tabeli `users_student` jest pole `t0` i jest kilka metod które zajmują się obliczeniem tego pola, jednak są one używane w różnych miejscach.

