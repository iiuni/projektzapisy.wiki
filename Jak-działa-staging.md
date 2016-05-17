W związku z duzym rozproszeniem danych dotyczących stagingu zbiorę tutaj kilka informacji i instrukcję obsługi serwera.

## Stan serwera

Strony serwowane przez proxy nginx i gunicorn na maszynie wirtualnej gdzieś w II. Adres strony głównej to 156.17.4.42:80. Wyświetlanie zabezpieczone jest basic_auth w nginx:
```
username: zapisy   
password: naprawcietemigracje
```

## Logowanie

W terminalu `ssh all@156.17.4.42`. Hasło `JanuszKorwinMikke2016`

## Cykl pracy z `git`

Katalog projektu to `/var/lib/projektzapisy/`. Polecenia które wymagają dostępu do remote'a (`git fetch`, `git pull` etc.) należy wywoływać z parametrem `https://username@github.com/lewymati/projektzapisy.git`. Np. zmiana brancha i pull:
```
git fetch https://bpodrygajlo@github.com/lewymati/projektzapisy.git
git checkout cyclical_reservations
git pull https://bpodrygajlo@github.com/lewymati/projektzapisy.git cyclical_reservations
```

## Obsługa `nginx` i `gunicorn_django`

* `nginx` - Serwer HTTP/Proxy: `sudo service nxinx {restart|whatever_you_want}`
* `gunicorn` - Serwer aplikacji. Uruchamianie: `sudo ./etc/init.d/zapisy_gunicorn (start|stop|restart)`. Nie powinno wymagać restartu po zmianie plików aplikacji (no pewnie oprócz template'ów).