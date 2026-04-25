# Wstęp

System Zapisów jest napisaną w Pythonie aplikacją serwerową. Na serwerze produkcyjnym (czyli w realu) uruchamiamy go za pomocą serwera [_Gunicorn_](//gunicorn.org) ukrytego za _Nginx'em_. _Stanem_ aplikacji zarządza serwer Postgresql.

Maszyna dla developera jest skonfigurowana tak, by nie różnić się zanadto od serwera produkcyjnego, ale jednocześnie być łatwą w użyciu i wygodną dla programisty. Nie wymaga od programisty żadnego konfigurowania ani wydawania wielu komend.

# Uruchamianie

## Instalacja oprogramowania

Na swoim komputerze musimy mieć zainstalowany [Virtualbox](https://www.virtualbox.org/), który pozwala nam uruchamiać maszyny wirtualne, oraz [Vagrant](https://www.vagrantup.com/), który potrafi tymi maszynami zarządzać i je łatwo konfigurować. W naszym projekcie mamy taką konfigurację, w pliku [`Vagrantfile`](https://github.com/iiuni/projektzapisy/blob/master-dev/Vagrantfile). Oba programy da się zainstalować na każdym sensownym systemie operacyjnym — przykładowe polecenia (należy zwrócić uwagę na wersję VirtualBox, czy współgra z Vagrantem):

Ubuntu:
```console
ja@mojkomputer:~$ sudo apt install virtualbox vagrant
```

Windows:
```console
PS C:\Users\user> winget install vagrant
PS C:\Users\user> winget install virtualbox
```

macOS (w tym ARM!):
```console
ja@mojmacwcaleniekomputer:~$ brew install virtualbox # lepiej zainstalować konkretną wersję z https://www.virtualbox.org/wiki/Downloads
ja@mojmacwcaleniekomputer:~$ brew install hashicorp/tap/hashicorp-vagrant
```

### Zmiany dla Ubuntu 24.04, nowych Debianów i być może nie tylko

Vagrant został wycofany z domyślnych repozytoriów Debiana (po [dyskusji](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1049999)) i Ubuntu (począwszy od wersji `noble`, przynajmniej jeśli chodzi o wersje LTS) w związku z rezygnacją z licencji MIT na rzecz Business Source Licence. Binarki są nadal dostępne w [repozytorium dostawcy](https://www.hashicorp.com/official-packaging-guide) i to z niego należy skorzystać, jeśli zależy nam na najnowszej wersji Vagranta. (Dodatkowo przy tej konfiguracji pod Ubuntu 24.04 dostajemy jeszcze podczas bootowania ostrzeżenie o niezgodność numerów wersji VirtualBoxa oraz _guest additions_, ale to ponoć żaden problem; zdaje się, że jedyna funkcjonalność spośród _guest additions_, z jakiej korzystamy, to współdzielenie katalogów, a więc nic przesadnie skomplikowanego.)

<details><summary>Jak można próbować zdusić ten komunikat (choć nie wiadomo, czy ma to sens)</summary><br/>

Jeśli wykonamy `vagrant plugin install vagrant-vbguest`, to podczas tworzenia nowej maszyny wirtualnej powyższy komunikat zmieni się, a przede wszystkim na maszynie wirtualnej zostaną pobrane i zainstalowane nowe pakiety (bodajże `build-essential` oraz `dkms` i ich zależności) oraz same _guest additions_. Przy kolejnych uruchomieniach maszyny wirtualnej dostajemy już tylko komunikat o tym, że wszystkie numery wersji są super. (Jeśli wtyczkę do Vagranta zainstalujemy, kiedy maszyna wirtualna jest już stworzona, należy wykonać jeszcze `vagrant vbguest --do install`.) Całość jednak istotnie wydłuża proces tworzenia maszyny wirtualnej, więc może być niezbyt wartościową stratą czasu (i cykli procesora).

Można oczywiście jeszcze zastanowić się, jak robić to lepiej, przykładowo stworzyć lokalny _box_ z Ubuntu, na którym już będą zainstalowane ww. pakiety i ew. pobrane _VirtualBox Guest Additions ISO_, żeby powtarzającym się działaniem wtyczki `vbguest` była tylko sama instalacja _guest additions_. Być może zamiast pobierania ww. ISO wystarczy mieć zainstalowany na maszynie _macierzystej_ pakiet `virtualbox-guest-additions-iso`, i sama wtyczka `vbguest` też nie jest chyba potrzebna (tj. pożądany efekt powinno się uzyskać przy użyciu samych poleceń VirtualBoksa, m.in. np. `VBoxManage guestcontrol id_lub_nazwa_VM updateguestadditions`), ale to tylko spekulacje do dalszego sprawdzenia.
</details> 

### Uruchamianie systemu na komputerach z ARM (w tym Apple Silicon):
Należy w pliku `Vagrantfile` zastąpić `ubuntu/codename64` _boxem_ `bento/ubuntu-numer` (np. `ubuntu/jammy64` zastąpić `bento/ubuntu-22.04`). Reszta powinna działać tak jak na normalnym komputerze. Należy pamiętać, by ta podmiana była trzymana lokalnie (np. w osobnym branchu, do którego merge'owany byłby aktualny `master-dev`) i nie została wpushowana do jakiegoś PR do "zwykłego" `master-dev`.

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

- Maszyna wirtualna może wejść w konflikt z BIOSem, a konkretnie Secure Boot może blokować jej poprawne uruchomienie. Należy wtedy podążyć jedną z dwóch ścieżek - wyłączyć Secure Boot w ustawieniach BIOSa albo ustawić klucz MOK:
  ```console
  ja@mojkomputer:projektzapisy$ openssl req -new -x509 -newkey rsa:2048 -keyout MOK.priv -outform DER -out MOK.der -nodes -days 36500 -subj "/CN=Nazwa_Klucza/"
  ja@mojkomputer:projektzapisy$ sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 ./MOK.priv ./MOK.der $(modinfo -n vboxdrv)
  ja@mojkomputer:projektzapisy$ sudo mokutil --import MOK.der
  ```
  Po trzecim poleceniu użytkownik zostanie poproszony o wymyślenie hasła. Będzie ono potrzebne tylko raz, przy ponownym uruchomieniu komputera. Restartujemy system. Na ekranie pojawi się nietypowy, niebieski ekran. Poprawna sekwencja dalszych kroków to kliknięcie Enroll MOK, Continue, Yes, wpisanie ustalonego przed chwilą hasła, Reboot. Właściwie wykonana procedura powinna pozwolić na uruchamianie maszyny wirtualnej przy jednoczesnym zachowaniu włączonego Secure Boot.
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
- Aby przetestować nasze zmiany na backendzie, należy skorzystać z unit testów. Aby je wywołać, należy wewnątrz maszyny wirtualnej wejść do 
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
- Użytkownicy **Windows 11** mogą napotkać na problemy związane z wydajnością maszyn wirtualnych uruchamianych w VirtualBoxie, w szczególności naszej deweloperskiej wersji systemu zapisów. Jeśli maszyna uruchamia się podejrzanie długo, a w jej podglądzie w VB widzimy ikonkę żółwika w prawym dolnym rogu, to należy się upewnić, że wyłączona jest opcja "Integralność pamięci" pod "Ustawienia / Prywatność i zabezpieczenia / Zabezpieczenia Windows / Zabezpieczenia urządzenia / Izolacja rdzenia", która może uniemożliwić VirtualBoxowi korzystanie z odpowiedniej akceleracji. Ponadato w "Funkcjach systemu Windows" ("Panel Sterowania / Programy / Włącz lub wyłącz funkcje systemu Windows") należy wyłączyć trzy opcje: "Platforma maszyny wirtualnej", "Podsystem Windows dla systemu Linux" oraz "Hyper-V", a następnie zrestartować komputer. Wtedy zamiast ikonki żółwika powinna się pojawić biała literka "V" na niebieskim tle (czwarta ikonka od prawej w panelu VB). 
- Jeśli nie korzystamy z IDE (np. VS Code) z odpowiednio skonfigurowanymi wtyczkami lintera, warto osobno sprawdzić formatowanie kodu przed spushowaniem zmian (w przeciwnym wypadku ryzykujemy, że niezgodności zostaną wykryte dopiero przez GitHub Actions, dostaniemy o tym niepokojącego maila, i będziemy trzeba zrobić kolejny _push_). Najłatwiej zrobić to łącząc się z maszyną wirtualną (`vagrant ssh`) i wykonując w jej katalogu `/vagrant/zapisy` polecenia
  ```console
  $ python3 -m flake8 --statistics .
  $ yarnpkg prettier --check apps/ 
  ```
  które skontrolują odpowiednio źródła Pythona oraz JS itp. (w tym drugim przypadku tylko w podkatalogu `apps/`; inne rzeczy, m.in. automatycznie wygenerowane, nas nie interesują). Ew. błędy w Pythonie należy skorygować ręcznie; dla JS trzeba (!) użyć polecenia
  ```console
  $ yarnpkg prettier --write apps/
  ```
  (i oczywiście scommitować zmiany). Analogiczne polecenia można wykonać na maszynie macierzystej, choć mogą wkraść się różnice m.in. w konfiguracji linterów czy nawet nazwach poleceń (w innych niż Ubuntu dystrybucjach `yarnpkg` może nazywać się `yarn`).
- Tam, gdzie "normalnie" użylibyśmy funkcji `print` do debugowania Pythonowych skryptów, warto zamiast tego użyć mechanizmu logów zapewnionego przez moduł `logging` ze standardowej biblioteki (używanego już zresztą bezpośrednio przez Django i dodatkowo w kilku miejscach jawnie w kodzie SZ), na przykład tak:
  ```python
  import logging
  logger = logging.getLogger(__name__)
  logger.info('Hello, world!')
  ```
  Informacja trafi do pliku wskazanego w konfiguracji w `settings.py` (słownik `LOGGING`), czyli, o ile nic tam się nie zmieni, do `zapisy/logs/djangoproject.log`.
  
  To, co skrypty piszą na `stderr` (ale z jakiegoś powodu już nie na `stdout`), dostępne jest przez `journalctl` zgodnie z działaniem `systemd`, jako którego usługa uruchamiany jest serwer Django. Możemy więc zamiast powyższego faktycznie użyć funkcji `print` (z kwargumentem `file=sys.stderr`), a potem na maszynie wirtualnej (`vagrant ssh`) wykonać `sudo journalctl -u runserver.service`.

# Podziękowania

Pierwszy set-up z użyciem Vagranta wprowadził do naszego projektu [**@florczakraf**](https://github.com/florczakraf). Obecne rozwiązanie z użyciem Ansible (i nie wymagające logowania się do maszyny wirtualnej) stworzyli [**@barnij**](https://github.com/barnij) i [**@receek**](https://github.com/receek) ([#888](https://github.com/iiuni/projektzapisy/pull/888/)).