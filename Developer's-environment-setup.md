# Wstęp

System Zapisów jest napisaną w Pythonie aplikacją serwerową. Na serwerze produkcyjnym (czyli w realu) uruchamiamy go za pomocą serwera [_Gunicorn_](//gunicorn.org) ukrytego za _Nginx'em_. _Stanem_ aplikacji zarządza serwer Postgresql.

Maszyna dla developera jest skonfigurowana tak, by nie różnić się zanadto od serwera produkcyjnego, ale jednocześnie być łatwą w użyciu i wygodną dla programisty. Nie wymaga od programisty żadnego konfigurowania ani wydawania wielu komend.

# Uruchamianie

## Instalacja oprogramowania

Na swoim komputerze musimy mieć zainstalowany [Virtualbox](https://www.virtualbox.org/), który pozwala nam uruchamiać maszyny wirtualne, oraz [Vagrant](https://www.vagrantup.com/), który potrafi tymi maszynami zarządzać i je łatwo konfigurować. W naszym projekcie mamy taką konfigurację, w pliku [`Vagrantfile`](https://github.com/iiuni/projektzapisy/blob/master-dev/Vagrantfile). Oba programy da się zainstalować na każdym sensownym systemie operacyjnym — w Ubuntu można skorzystać z wersji w repozytorium:

```console
ja@mojkomputer:~$ sudo apt install virtualbox vagrant
```

Analogicznie polecenia na Windowsie:

```console
PS C:\Users\user> winget install vagrant
PS C:\Users\user> winget install virtualbox
```

## Uruchamianie developerskiej wersji Systemu Zapisów

Klonujemy niniejsze repozytorium na swój komputer. Następnie otwieramy terminal w jego głównym katalogu (albo którymkolwiek podkatalogu) i wydajemy polecenie:
```console
ja@mojkomputer:projektzapisy$ vagrant up
```

Vagrant ściągnie z internetu świeży obraz maszyny wirtualnej z systemem Ubuntu, a następnie uruchomi proces instalacji (prawie) wszystkiego, co jest potrzebne by System Zapisów działał. Ten proces nazywa się _provisioning_ i został przez nas zaprogramowany w [_playbooku Ansible_](infra/playbooks/dev/playbook.yml).

Gdy _provisioning_ się zakończy i powyższe kroki zostaną wykonane, może konieczne być wykonanie polecenia:  
```console
ja@mojkomputer:projektzapisy$ vagrant reload
```

Gdy proces się zakończy, należy chwilkę odczekać, a następnie wejść (z komputera-hosta) na adres http://0.0.0.0:8000 (lub localhost:8000), gdzie nasłuchuje serwer testowy naszej aplikacji (uruchomiony w maszynie wirtualnej).

### Ładowanie obrazu bazy

Przed uruchomieniem maszyny warto ściągnąć obraz bazy danych (link można znaleźć na Slacku, na kanale `#db_backups`), rozpakować go i umieścić (plik `ii_zapisy_dump_dev.sql`) w głównym katalogu `projektzapisy/`. _Provisioner_ instalujący oprogramowanie wychwyci ten plik i załaduje go do maszyny wirtualnej.

Obraz bazy jest zanonimizowany. Zamazane są w nim nazwiska, adresy email i inne „wrażliwe” dane. Hasła wszystkich użytkowników są zamienione na `pass`. Użytkownikami z uprawnieniami administratora są np. `mbiernacka`, `asm`.

### Wyłączanie maszyny, ponowna instalacja

Maszynę wirtualną można wyłączyć poleceniem `vagrant halt` lub nawet zniszczyć, poleceniem `vagrant destroy`. Odpalenie polecenia `vagrant provision` gdy maszyna jest uruchomiona spowoduje powtórzenie procesu instalacji — można to zrobić, gdy nasz _playbook_ uległ zmianie, albo gdy chcemy załadować od nowa bazę danych.

## Co jest w tej konfiguracji?

W konfiguracji Vagranta katalog projektu (czyli `projektzapisy/`) na naszym komputerze jest zmapowany do `/vagrant/` w maszynie wirtualnej. W maszynie wirtualnej uruchomione są dwie istotne dla nas usługi systemowe:
1. Serwer testowy naszej aplikacji zapisy, uruchomiony za pomocą polecenia `python manage.py runserver` z katalogu `/vagrant/zapisy/`. Serwer ten jest zdecydowanie mniej wydajny niż ten produkcyjny, ale za to przeładowuje aplikację zawsze, gdy zmieni się jej kod. Dzięki temu możemy programować (na maszynie hosta) i na żywo widzieć efekty.
2. Kompilator _assetów_ (Javascript/Typescript/Vue/style) obserwujący zmiany w plikach. Uruchomiony za pomocą polecenia `yarnpkg dev:watch`. Dzięki temu możemy programować we front-endzie i na żywo widzieć efekty (więcej informacji: [Praca nad front-endem](Pliki-statyczne-w-Systemie-Zapisów)).

# Inne porady

- Live-kompilator assetów nie poradzi sobie, gdy dodajemy nowy _bundle_ (w pliku `asset-defs.js`) lub jakieś zależności (do pliku `package.json`). Musimy wtedy zrestartować maszynę wirtualną (poleceniem `vagrant reload`).
- Gdy dodajemy jakąś zależność Pythonową (do plików `requirements.*.txt`), musimy przeprowadzić jeszcze raz _provisioning_.
- Jeśli chcemy, by Django wygenerowało nam migracje po zmianach w strukturze bazy danych, musimy zalogować się do maszyny wirtualnej:
  ```console
  ja@mojkomputer:projektzapisy$ vagrant ssh 
  ```
  wewnątrz maszyny wirtualnej wchodzimy do katalogu `/vagrant/zapisy` i odpalamy polecenie:
  ```console
  (env3) vagrant@ubuntu-focal:/vagrant/zapisy$ python manage.py makemigrations
  ```
- Aby przetestować nasze zmiany na backend'ie należy skorzystać z unit testów. Aby je wywołać należy wewnątrz maszyny wirtualnej wejść do 
  katalogu `/vagrant/zapisy` i odpalić polecenie:
  ```console
  (env3) vagrant@ubuntu-focal:/vagrant/zapisy$ python manage.py test
  ```
  Komenda ta odpala wszystkie testy i informuje nas o ich wyniku. Jeżeli zmieniamy lub dodajemy nową logikę należy zmodyfikować/dodać nowe 
  testy pokrywające wszystkie przypadki. Więcej o unit testach w [Django](https://docs.djangoproject.com/en/4.2/topics/testing/overview/) i 
  w [Pythonie](https://docs.python.org/3/library/unittest.html#module-unittest).
- Jeśli maszyna wirtualna zacina się podczas _provisioningu_ (na przykład na kroku _Gathering facts_), warto go przerwać (<kbd>Ctrl+C</kbd>) i uruchomić od nowa (`vagrant provision`).
- Łączenie się z deweloperską bazą danych zostało opisane na osobnej stronie wiki: [Łączenie się z serwerem bazy danych środowiska deweloperskiego](https://github.com/iiuni/projektzapisy/wiki/Łączenie-się-z-serwerem-bazy-danych-środowiska-deweloperskiego)
- Użytkownicy **Windowsa** napotykają często na bardzo trudne do zdiagnozowania kłopoty związane z kodowaniem końca linii. W Windowsie koniec linii koduje się za pomocą `\r\n` (CRLF — _carriage return, line feeed_), zaś w Uniksie/Linuksie tylko za pomocą `\n` (LF). Nasz kod jest uruchamiany na Linuksie, więc w naszym projekcie trzymamy się standardu uniksowego. Git na Windowsie próbuje być jednak mądrzejszy i przy klonowaniu repozytorium zamienia `\n` na `\r\n` — co prowadzi do problemów z maszyną wirtualną. By upewnić się, że:
  - Klonujemy pliki bez konwertowania, oraz;
  - Nie wrzucamy do repozytorium plików z windowsowymi końcami linii; 

  Należy ustawienie Git-a [`core.autocrlf` ustawić na `input`](https://stackoverflow.com/a/41282375).
- Użytkownicy **Windows 11** mogą napotkać problemy związane z wydajnością maszyn wirtualnych uruchamianych w VirtualBoxie, w szczególności naszej deweloperskiej wersji systemu zapisów. Jeśli maszyna uruchamia się podejrzanie długo, a w jej podglądzie widzimy ikonkę żółwika w prawym dolnym rogu, to należy się upewnić, że wyłączona jest opcja "Integralność pamięci" pod "Ustawienia > Prywatność i zabezpieczenia > Zabezpieczenia Windows > Zabezpieczenia urządzenia > Izolacja rdzenia", która może uniemożliwić VirtualBoxowi korzystanie z odpowiedniej akceleracji. Ponadato w "Funkcjach systemu Windows" (Panel Sterowania > Programy > Włącz lub wyłącz funkcje systemu Windows) należy wyłączyć 3 opcje: "Platforma maszyny wirtualnej", "Podsystem Windows dla systemu Linux" oraz "Hyper-V", a następnie zrestartować komputer. Wtedy zamiast ikonki żółwika powinna się pojawić biała literka "V" na niebieskim tle (czwartka ikonka od prawej w panelu Virtual Boxa). 
- Przed pushowaniem zmian należy zainstalować yarn i w katalogu /zapisy wpisać polecenie
  ```console 
  ja@mojkomputer:projektzapisy/zapisy$ yarn prettier --check apps
  ```
  które wypisze nazwy plików, w których są problemy z formatowaniem lub
  ```console
  ja@mojkomputer:projektzapisy/zapisy$ yarn prettier --write apps
  ```
  które od razu sformatuje pliki. To pomoże uniknąć problemów z linterem – narzędziem do testów przeprowadzanych na githubie po zapushowaniu, które 
  sprawdza napisany kod pod kątem błedów z formatowaniem.

- podczas debbunging przydatna może okazać się możliwość wyświetlania różnych wartości. Często robi się to za pomocną zwykłych print statementów, aczkolwiek to podejście nie zadziała przy Systemie Zapisów i należy skorzystać z loggowania. W wybranym module należy użyć np. biblioteki logging:
  ```python
  import logging
  logging.basicConfig(level=logging.INFO,format='%(asctime)s [%(name)-20.20s]  %(message)s')
  logger = logging.getLogger(__name__)
  logger.info('hello world')
  ```
  Zapisanego loga należy szukać w logach systemu, których lokalizacja jest określona w obiekcie LOGGING w pliku projektzapisy\zapisy\zapisy\settings.py (na dzień pisania tej informacji jest to plik /vagrant/zapisy/logs/djangoproject.log)

# Podziękowania

Pierwszy set-up z użyciem Vagranta wprowadził do naszego projektu [**@florczakraf**](https://github.com/florczakraf). Obecne rozwiązanie z użyciem Ansible (i nie wymagające logowania się do maszyny wirtualnej) stworzyli [**@barnij**](https://github.com/barnij) i [**@receek**](https://github.com/receek) ([#888](https://github.com/iiuni/projektzapisy/pull/888/)).