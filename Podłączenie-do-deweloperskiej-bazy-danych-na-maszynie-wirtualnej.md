# Podłączenie do deweloperskiej bazy danych wewnątrz maszyny wirtualnej

Aby móc wykonywać polecenia do deweloperskiej bazy danych wystarczy zalogować się do maszyny wirtualnej:

```console
ja@mojkomputer:projektzapisy$ vagrant ssh 
```

a następnie wykonać polecenie:

```console
(env3) vagrant@ubuntu-focal:/vagrant/zapisy$ psql -h localhost -U fereol
```

i podając następnie hasło do bazy danych. Aktualne credentiale dostępne są w pliku [env/.env](https://github.com/iiuni/projektzapisy/blob/master-dev/env/.env) pod zmiennymi `DATABASE_NAME` ,`DATABASE_USER`, `DATABASE_PASSWORD`.

# Podłączenie do deweloperskiej bazy danych z lokalnej maszyny

Czasami, wygodniej jest pracować z bazą danych za pomocą klienta SQL niż korzystając z CLI z wnętrza maszyny wirtualnej.

W tym celu należy zmodyfikować pliki konfiguracyjne Postgres'a. Zmiany tych plików zostają z nami do momentu zniszczenia maszyny wirtualnej poleceniem `vagrant destroy`.

Należy zalogować się do maszyny wirtualnej:

```console
ja@mojkomputer:projektzapisy$ vagrant ssh 
```

Następnie, należy przejść do katalogu Postgresa, warto zauważyć, że wersja z czasem może się różnić. W naszym przykładzie jest to wersja `12`.

```console
(env3) vagrant@ubuntu-focal:/vagrant/zapisy$ cd /etc/postgresql/12/main
```

W tym momencie dodajemy do plików konfigurację umożliwiającą łączenie się do bazy danych Postgres z poza maszyny wirtualnej. Najwygodniej będzie to zrobić poniższymi poleceniami:

```console
(env3) vagrant@ubuntu-focal:/etc/postgresql/12/main$ echo "listen_addresses = '*'" | sudo tee -a postgresql.conf
```

```console
(env3) vagrant@ubuntu-focal:/etc/postgresql/12/main$ echo "host all all 0.0.0.0/0 trust" | sudo tee -a pg_hba.conf
```

Ostatnim krokiem jest przeładowanie konfiguracji poleceniem:

```console
(env3) vagrant@ubuntu-focal:/etc/postgresql/12/main$ sudo service postgresql restart
```

Po wykonaniu powyższych kroków jesteśmy w stanie połączyć się z bazą danych używając tych samych credentiali, których używaliśmy do łączenia się poprzez CLI. Jedyną różnicą jest port, który został przekierowany w [pliku Vagrantfile](https://github.com/iiuni/projektzapisy/blob/master-dev/Vagrantfile#L23) z `5432` na `15432` oraz IP hosta bazy danych - `127.0.0.1`.





  