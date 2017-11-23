## Overview
W Zapisach korzystamy z TypeScriptu i LESSa, a także z vue.js. Kompilacja assetów do formatu nadającego się dla przeglądarki (JS ES5 zminifikowany i złożony do jednego pliku, CSS) odbywa się przy użyciu [Webpacka](http://webpack.github.io/). Webpack odpalany jest w ramach [node.js](http://nodejs.org/), wersja 9. Dzięki temu procesowi nasz kod powinien odpalać się w zasadzie każdej przeglądarce, nawet jakichś IE8 i tym podobnym.

## Motywacja
System staticfiles w Django jest dziś naszym zdaniem niewystarczający do pracy na frontendzie, bo w Django te pliki faktycznie są statyczne - Django w zasadzie ogranicza się do kopiowania ich pomiędzy folderami. Istnieje projekt [pipeline](https://django-pipeline.readthedocs.io/en/latest/), ale jest to dość niszowa opcja. Brak dobrze działającego supportu dla TypeScriptu (trzeba to robić samemu), vue.js prawdopodobnie w ogóle nie byłby możliwy. Webpack jest znacznie bardziej popularnym i w związku z tym kompletnym rozwiązaniem.

## Terminologia
Nazwa "pliki statyczne", choć rozpowszechniona w Django, wydaje się być o tyle nietrafna, że, jak wspomniano wyżej, te pliki nie są statyczne i wymagają procesu kompilacji. W związku z tym będą one tutaj nazywane zbiorczo "assetami".

## Instalacja:
Obecna konfiguracja vagranta zawiera wszystkie potrzebne zależności. Jeżeli postawiłeś vagranta wcześniej, wykonaj `vagrant provision`. Alternatywa: `vagrant destroy` i `vagrant up`, ale to zajmie około 15 min.

Po zainstalowaniu wszystkich zależności w systemie pozostaje jeszcze zainstalowanie paczek Node'owych. Przejdź w tym celu do głównego katalogu aplikacji (tam, gdzie znajduje się `manage.py`) i uruchom `npm i`.

**UWAGA:** Na Windowsie są problemy wynikające z braku wsparcia dla linków w systemie plików wewnątrz Vagranta (na linuxie). Rozwiązanie:
1. `npm i` _z poziomu Windowsa_ (potrzebne Node.js zainstalowane na Windowsie; użyj wersji 9.x)
2. `npm i node-sass --no-bin-links` _z poziomu Linuxa/Vagranta_ - jeżeli wyskoczą błędy, nie przejmujemy się

Potem powinno dać się już uruchamiać Webpacka wewnątrz Vagranta.

## Szczegóły
Webpack jest dość niskopoziomowym systemem i sam nie narzuca żadnej konwencji; w związku z tym system opisany poniżej jest zaprojektowany przez nas. Jeżeli jest jakaś propozycja ulepszenia go, można to bez problemu zrobić.

Po uruchomieniu kompilacji Webpack będzie szukał plików o nazwie `asset-defs.ts` w głównym katalogu aplikacji oraz w katalogu `apps/`. Format tego pliku jest następujący:

```
module.exports = {
    // opcjonalne
    bundles: {
	"testBundle": [
            "file1.ts",
            "file2.less"
        ],
    },
    // opcjonalne
    rawfiles: [
        "raw/file1.jpg"
    ],
};
```

Eksportujemy obiekt zawierający klucze `bundles` oraz `rawfiles`.

### `bundles`
"Bundle" to nic innego jak zbiór plików .ts, .less czy .css. `bundles` to obiekt, w którym kluczami są nazwy bundle'i, zaś wartościami tablice plików składjących się na dany bundle.

### `rawfiles`
Pliki, które nie zostaną przepuszczone przez proces kompilacji; zamiast tego zostaną po prostu skopiowane do katalogu wyjściowego. Opcja ta służy do pracy z obrazami czy dokumentami (pdf), a także do integracji ze starym systemem opartym o wspomniany wyżej plugin pipeline. Więcej o tym niżej.

<br>
Ścieżki podane w obu tych obiektach mogą być absolutne lub relatywne. W tym drugim przypadku zakłada się, że odnoszą się one do folderu o nazwie `assets`, który znajduje się w tym samym katalogu, co plik `asset-defs.ts`.

Struktura plików dla podanej wyżej konfiguracji mogłaby wyglądać tak:
```
<zapisy>
   apps
      news
          asset-defs.ts
          assets
              file1.ts
              file2.less
              raw
                  file1.jpg
```

### Kompilacja
Podczas kompilacji każdy bundle kompilowany jest do jednego pliku dla każdego typu plików wejściowych. Innymi słowy, pliki .ts należące do jednego bundle'a zostaną skompilowane do jednego pliku .js, zaś pliki .less - do jednego pliku .css. Folderem wyjściowym dla kompilacji jest `compiled_assets` w głównym katalogu projektu. Skompilowane bundle zostaną wrzucone bezpośrednio do tego folderu, zaś rawfiles zostaną wrzucone do folderu o tej samej nazwie jak ten, w którym znajdował się plik `asset-defs.ts`. Innymi słowy, w przypadku opisanym powyżej, plik `file1.jpg` byłby w `compiled_assets/news/file1.jpg` po kompilacji.
**WAŻNE:** do nazwy każdego bundle'a doklejana jest nazwa folderu, w którym znajdował się jego `asset-defs.ts`. Dla przykładu, powyższy bundle nazywał by się tak naprawdę `news-testBundle`. Zasada ta nie dotyczy bundli zdefiniowanych w pliku `asset-defs.ts` w głównym katalogu.

### Uruchamianie kompilacji
tl;dr: uruchom `runserver`. Odpali to serwer Django i kompilator assetów naraz. Kompilator assetów będzie rekompilował pliki przy zmianach.

***

Kompilację uruchamia się skryptami zdefniowanymi w `package.json`. Dostępne są trzy tryby:
* `npm run devw` - uruchom w trybie developerskim (nie minifikuje, wrzuca sourcemapy, itd) i watchuj pliki (automatyczna rekompilacja przy zmianach; efekt po odświeżeniu strony)
* `npm run dev` - jak wyżej, ale bez watcha
* `npm run build` - zbuduj projekt przy ustawieniach produkcyjnych (bez sourcemap, skrypty i style zminifikowane, itd)
Dostępny jest skrypt, który naraz odpala `manage.py runserver` i `npm run devw`. Jest to `run.py` w głównym katalogu, zaliasowany na `runserver`.

## Integracja z Django
(W zasadzie) nie korzystamy z Djangowego systemu staticfiles. Zamiast tego w folderach aplikacji trzymamy foldery `assets`, a Webpack znajduje je sobie i kompiluje, tak jak opisano powyżej. Integrację zapewnia paczka [`django-webpack-loader`](https://github.com/ezhome/django-webpack-loader). Korzystanie z niej jest proste: musimy najpierw załadować zdefiniowany przez nią template tag: `{% load render_bundle from webpack_loader %}`. Następnie wrzucamy bundle w następujący sposób: `{% render_bundle "news-testBundle" %}`. Ten tag wygeneruje tagi `<script>` i `<style>`, które wczytają nasze skompilowane assety.

**(Nie tak ważny) szczegół techniczny**: Django ma wpisane `compiled_assets` w ustawieniu `STATICFILES_DIRS`. Chodzi o to, by:
1. Przy `DEBUG = True` serwer developmentowy serwował pliki z tego katalogu
2. Przy deployu można było standardowo zebrać wszystkie pliki używając `collectstatic`. Wydawałoby się, że prościej byłoby po prostu od razu serwować skompilowane assety z `compiled_assets`, jednak `collectstatic` zbierze także niezbędne statiki z `django.contrib.auth`.

## Stary system `pipeline.py`
Do tej pory korzystaliśmy z systemu opartego o plugin `pipeline`. Jego filozofia jest dość podobna - definiujemy bundle JS-ów i CSS-ów w pliku konfiguracyjnym, a potem wrzucamy je do template'ów. Defnicje można znaleźć w `zapisy/pipeline.py`. Docelowo chcemy pozbyć się tego systemu w zupełności. W tej chwili serwis korzysta jeszcze ze starych skryptów i CSS-ów, zatem wszystkie te pliki znajdują się `<root>/assets/legacy` i są zdefiniowane jako rawfiles w `asset-defs.ts`. Dzięki temu są one kopiowane do katalogu docelowego, a stamtąd serwuje je pipeline.