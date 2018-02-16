# Wprowadzenie
Prototyp SZ to aplikacja, która umożliwia studentom przygotowanie “na sucho” planu zajęć przed zapisami. Interfejs wyświetla siatkę godzin oraz listę możliwych do wybrania przedmiotów, które mogą być filtrowane i przypinane. Prototyp umożliwia zapis na dane kursy po rozpoczęciu zapisów na dany semestr.
Technologie
Aplikacja jest napisana w technologii vue.js ze wsparciem TypeScript. Obsługa zdarzeń serwerowych odbywa się poprzez HTTP (REST API)

# Szczegółowy opis użytych technologii:
Fullcalendar - https://github.com/CroudSupport/vue-fullcalendar implementacja biblioteki Fullcalendar napisana w Vue. Jest on użyty jako komponent kalendarza, który wyświetla siatkę godzin. 
Vuex - wtyczka do Vue, odpowiada za zarządzanie stanem front-endu po stronie przeglądarki. Istnieje jeden centralny store, który przechowuje cały stan aplikacji wystawiając odpowiednie metody umożliwiające jego zmianę
Bootstrap v4 - biblioteka komponentowa CSS, umożliwia łatwe i szybkie tworzenie designu aplikacji. (Patrz dependency: Bootstrap Upgrade)
Toastr - mała biblioteczka odpowiadająca za powiadomienia (typu alert)

# Architektura i design

Aplikacja ma strukturę komponentową, a same komponenty są podzielone na kilka rodzajów:
Api - odpowiada za obsługę zdarzeń i komunikację z serwerem poprzez REST API
Components - komponenty “wizualne” aplikacji
Services - komponenty serwisowe, odpowiadają za wykonanie pewnych czynności związanych z logiką biznesową po stronie klienta
Shared - współdzielone stałe, konfiguracje etc
Store - centralny magazyn danych dla aplikacji (Vuex)

Aplikację można podzielić na główne komponenty:
1. Obszar prototypu - siatka godzin w formie kalendarza
2. Lista przedmiotów
3. Obszar na informacje(w tym momencie tylko ECTS)
4. Obszar na alerty - wszelkiego rodzaju powiadomienia
5. Filtry - identycznie jak wcześniej

# Komunikacja z serwerem
Klient komunikuje się z serwerem za pomocą REST API poprzez protokół HTTP. Wewnętrzna implementacja jest oparta o Fetch API.
Dostępne są następujące zasoby API:
GET /api/semesters/current - zwraca obecnie aktywny Semestr
GET /api/semesters/<id>/courses - zwraca listę kursów dla danego semestru (id)
GET /api/records - zwraca listę rekordów dla obecnie zalogowanego użytkownika
GET /api/groups/enrollment - zwraca liczniki grup - zapisani, w kolejce, limit
POST /api/groups/pin - przypina użytkownika do grupy
POST /api/courses/enroll - dopisuje użytkownika do grupy

# Zidentyfikowane problemy
Podczas prac zostały zidentyfikowane następujące problemy:
Współpraca Vagrant - node, npm - rozwiązany 
Napotkaliśmy na wiele trudności z integracją npm oraz naszego środowiska Vagrant.
Biblioteki w TypeScript - rozwiązany
TypeScript nie wspiera natywnych bibliotek js - potrzebne są do nich typy. Do tych popularniejszych istnieją już napisane typy w npm. W przypadku Fullcalendara, trzeba było ręcznie zarejestrować paczkę w naszym kodzie.
Stopień skomplikowania danych/modelu/dostępu
Zalecane jest podzielenie danych zgodnie z poniższym diagramem oraz ustawienie cache, który będzie je przechowywał. W przeciwnym przypadku aplikacji grozi znaczny spadek wydajności.

![](https://image.ibb.co/e0q6bS/Screen_Shot_2018_02_16_at_23_48_44.png)

# Bootstrap Upgrade

System zapisów używa starej wersji bootstrapa i jquery (1+). W związku z tym podjęta została decyzja o podbiciu tych bibliotek do najnowszych wersji, co wymusza przepisanie na nowo widoków w aplikacji. Ma to na celu ujednolicenie wyglądu aplikacji oraz poprawne działanie nowego Prototypu.
W tym celu podjęte zostały następujące kroki: 
Import najnowszej wersji bootstrapa do SZ
Usunięcie starej wersji bootstrapa ze wszystkich widoków
Przepisane zostały podstawowe widoki aplikacji (base)
Przepisana została(z małymi wyjątkami wymagającymi przepisania js -> ts) aplikacja courses

Zasady postępowania:
Identyfikacja pożądanego wyglądu
Próba uproszczenia istniejących wzorców(template)
Upgrade klas CSS
Sprawdzenie wyglądu w przeglądarce, podstawowe testy i akcje(np klikanie po stronie)
Ewentualne poprawki


Jest wysoce prawdopodobne, że w celu poprawnego przepisania widoków, będzie trzeba zmienić ich strukturę( np. Problem extend - include)