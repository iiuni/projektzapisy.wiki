# Instrukcja
By uruchomić ocenę zajęć należy wejść do panelu admina. W formularzu edycji aktualnego semestru należy kliknąć checkbox _Ocena aktywna_.

# Generowanie ankiet

By studenci mogli oceniać zajęcia, muszą być wygenerowane ankiety. Ankiety generują się automatycznie dla każdego nowo stworzonego obiektu `Group` (grupy zajęciowej), `CourseInstance` (przedmiotu, o ile ma egzamin) i `Semester` (ankieta ogólna).

Jeśli ankiety dla któregoś z tych obiektów nie mogły się wygenerować automatycznie (na przykład obiekty zostały utworzone zanim kod generujący ankiety był na serwerze, czyli przed 3 lutego 2020, należy uruchomić polecenie
```
python manage.py create_polls
```

**Uwaga:** Trzeba to będzie zrobić w semestrze letnim 2019/20, w semestrze zimowym oraz semestrze letnim 2020/21 (bo obiekty semestrów są obecne w bazie 3 lutego 2020).
