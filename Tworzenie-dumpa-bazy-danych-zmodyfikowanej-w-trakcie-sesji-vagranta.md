Zmiany wprowadzane w bazie danych w czasie sesji vagranta są tymczasowe, tzn. znikną kiedy znów załadujemy system, ponieważ nie modyfikują pliku _ii_zapisy_dump_dev.sql_.
Żeby wygenerować nowy zrzut bazy danych ze zmianami wprowadzonymi w aktywnej sesji należy wykonać następujące kroki.
1. Połączyć się z maszyną za pomocą ssh ([instrukcję łączenia się przez ssh i informacje o danych do logowania można znaleźć tutaj](https://github.com/iiuni/projektzapisy/wiki/%C5%81%C4%85czenie-si%C4%99-z-serwerem-bazy-danych-%C5%9Brodowiska-deweloperskiego))
2. Uruchomić na maszynie wirtualnej polecenie: `pg_dump fereol -h 127.0.0.1 -U fereol > my_dump.dump`
3. Potem **lokalnie**, w głównym katalogu repozytorium (tym w którym znajduje się m.in. Vagrantfile) uruchomić następujące komendy:
    * `vagrant ssh-config > config.txt`
    * `scp -F config.txt default:/home/vagrant/my_dump.dump .`
4. Jeśli chcemy żeby vagrant używał naszego dumpa, musimy zmienić mu nazwę na _ii_zapisy_dump_dev.sql_