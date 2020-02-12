Aby używać funkcjonalności tworzenia propozycji planu trzeba zalogować się na stronę Google dla developerów, aby móc skonfigurować i używać API służącego do łączenia się z dyskiem Google oraz pracy na arkuszach Google będących na dysku.

**Ważne:** Upewnij się że na stronie Google dla developerów jesteś zarejestrowany kontem Google pod które masz podpięty dysk, którego system zapisów będzie używać.

Co zrobić krok po kroku:
1. Należy wejść na https://console.developers.google.com/apis stronę i zalogować się.
2. W górnym lewym rogu strony koło ikonki GoogleAPI jest rozwijane menu, które należy kliknąć. Pojawią się dostępne projekty dla danego konta. Teraz jeśli nie masz projektu dla systemu zapisów to stwórz nowy.
3. Rób to co każą instrukcje.
4. Teraz znowu klikając w te rozwijane menu otwórz projekt który właśnie stworzyłeś.
5. Na tej stronie kliknij **WŁĄCZ INTERFEJSY API I USŁUGI**.
6. Wyszukaj na stronie **Google Sheets API** i kliknij na to. Przekieruje Cie to do strony API.
7. Kliknij niebieski guzik z napisem **WŁĄCZ**.
8. Kliknij na logo **GoogleAPIs**. Po lewej stronie jest pionowe menu, kliknij na nim **Dane logowania**.
9. Na stronie na którą zostałeś przekierowany kliknij guzik z napisem **UTWÓRZ DANE LOGOWANIA** i wybierz z listy **konto usługi**.
10. Tutaj jest prosty formularz który należy wypełnić. Jako rolę na etapie drugim formularza wybierz Projekt-> Właściciel. Na etapie 3 zostaw wszystko puste, ale kliknij guzik **Utwórz klucz**. Na modala, który wysunął się po prawej stronie wybierz **JSON** i kliknij utwórz. Kliknij na dole zakończ.
11. Na twój komputer pobrał się plik formatu json. Teraz wszystkie elementy z tego pliku trzeba wpisać do .env. Są tam już gotowe pola które tylko trzeba uzupełnić danymi. Nazwy są takie same lub analogiczne w .env i w tym pliku json.
13. Teraz należy wejść na dysk Google(dysk podpięty do konta, na którym działo się wszystko wyżej opisane) i stworzyć 3 arkusze: Wyniki głosowania, Pracownicy i Przydział zajęć.

Ostatnią rzeczą do zrobienia jest wejście do każdego arkusza i zrobić w nim następujące rzeczy:

a) kliknij w prawym górnym rogu guzik z napisem **udostępnij** i do pola **osoby** przekopiuj maila z pliku json, który wcześniej pobrałeś. Upewnij się, że dajesz uprawnienia, że może edytować i kliknij gotowe.

b) W url strony jest zawarte id pliku, musisz je przekopiować i wkleić do .env. W .env masz trzy pola do uzupełnienia:

VOTING_RESULTS_SPREADSHEET_ID=id arksuza Wyniki głosowania

CLASS_ASSIGNMENT_SPREADSHEET_ID=id arkusza Przydział zajęć

EMPLOYEES_SPREADSHEET_ID=id arksuza Pracownicy

Jak uzyskać id? Z url strony arkusza, np:

url: https://docs.google.com/spreadsheets/d/1jy195Cvfly7SJ1BI_-eBDjB4tx706ra35GCdFqmGDVM/edit#gid=0

id: 1jy195Cvfly7SJ1BI_-eBDjB4tx706ra35GCdFqmGDVM

Czyli id arkusza to napis pomiędzy /d/ a /edit(lub bez /edit na końcu).

To wszystko, teraz aplikacja łączy się z dyskiem i plikami, które można czytać i edytować.