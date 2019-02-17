## Overview
W Zapisach korzystamy z TypeScriptu i less/sass + frontendowych frameworków jak vue.js czy React. Kompilacja assetów do formatu nadającego się dla przeglądarki (JS zminifikowany i złożony do jednego pliku, less/sass -> CSS) odbywa się przy użyciu [Webpacka](http://webpack.github.io/). Webpack odpalany jest w ramach [node.js](http://nodejs.org/). Dzięki temu procesowi:
1. Możemy korzystać z technologii przyjemniejszych niż te natywnie dostępne w przeglądarkach (czysty ES6/CSS)
2. Nie trzeba się nadmiernie przejmować przy używaniu nowych technologii; wszystkie cztery nowoczesne przegląradki (Edge, Safari, Chrome, FF) powinny sobie radzić z naszym frontowym kodem spokojnie do kilku wersji wstecz. Jeżeli nie używa się nadmiernie zaawansowanych feature'ów (WebSockety czy WebWorkery) jest spora szansa, że uda się również na IE 10/11.

## Motywacja
System staticfiles w Django jest dziś naszym zdaniem niewystarczający do pracy na frontendzie, bo w Django te pliki faktycznie są statyczne - Django w zasadzie ogranicza się do kopiowania ich pomiędzy folderami. Istnieje projekt [pipeline](https://django-pipeline.readthedocs.io/en/latest/), ale jest to dość niszowa opcja. Brak dobrze działającego supportu dla TypeScriptu (trzeba to robić samemu), vue.js prawdopodobnie w ogóle nie byłby możliwy. Webpack jest znacznie bardziej popularnym i w związku z tym kompletnym rozwiązaniem.

## Terminologia
Nazwa "pliki statyczne", choć rozpowszechniona w Django, wydaje się być o tyle nietrafna, że, jak wspomniano wyżej, te pliki nie są statyczne i wymagają procesu kompilacji. W związku z tym będą one tutaj nazywane zbiorczo "assetami".

## Instalacja:
Obecna konfiguracja vagranta zawiera wszystkie potrzebne zależności. Jeżeli Twoja maszyna wirtualna była postawiona przed ~kwietniem 2018, wykonaj `vagrant provision`. Alternatywa: `vagrant destroy` i `vagrant up`, ale to zajmie około 15 min.
Żadna dalsza konfiguracja nie jest wymagana.

## Integracja z Django: szybki przegląd
(W zasadzie) nie korzystamy z Djangowego systemu staticfiles.
Zamiast tego w folderach aplikacji trzymamy foldery `assets`, a Webpack znajduje je sobie i kompiluje, tak jak opisano powyżej.
Integrację zapewnia paczka [`django-webpack-loader`](https://github.com/ezhome/django-webpack-loader).
Korzystanie z niej jest proste: najpierw definiujemy nasze _bundles_ w pliku `asset-defs.ts`;
następnie musimy załadować zdefiniowany przez nią template tag: `{% load render_bundle from webpack_loader %}`.
Potem wrzucamy bundle w następujący sposób: `{% render_bundle "news-testBundle" %}`.
Ten tag wygeneruje tagi `<script>` i `<style>`, które wczytają nasze skompilowane assety.
(Szczegółowe wyjaśnienie poniżej)


## Szczegóły
Webpack jest dość niskopoziomowym systemem i sam nie narzuca żadnej konwencji; w związku z tym system opisany poniżej jest zaprojektowany przez nas. Jeżeli jest jakaś propozycja ulepszenia go, można to bez problemu zrobić.

Po uruchomieniu kompilacji Webpack będzie szukał plików o nazwie `asset-defs.ts` w głównym katalogu aplikacji oraz (rekurencyjnie) w katalogu `apps/`. Format tego pliku jest następujący:

```
export default {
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

Eksportujemy (jako `default export`) obiekt zawierający klucze `bundles` oraz `rawfiles`. Ścieżki podane w obu tych obiektach mogą być absolutne lub relatywne. W tym drugim przypadku zakłada się, że odnoszą się one do folderu o nazwie `assets`, który znajduje się w tym samym katalogu, co plik `asset-defs.ts`. Poniżej podano objaśnienie obu sekcji.

### `bundles`
"Bundle" to nic innego jak zbiór plików .ts, .less czy .css. `bundles` to obiekt, w którym kluczami są nazwy bundle'i, zaś wartościami tablice plików składających się na dany bundle. Do tablicy wystarczy wpisać tylko _entry points_ (punkty wejściowe); wszystkie pliki importowane pośrednio lub bezpośrednio przez jakikolwiek punkt wejściowy zostaną automatycznie dodane do bundle. Do nazwy bundle zostanie dodana z przodu nazwa aplikacji Django, do której ten bundle należy, oraz myślnik (`-`).

Bundle można potem załadować w template .html w następujący sposób:
1. Należy załadować (oczywiście tylko raz w danym pliku) odpowiedni tag: `{% load render_bundle from webpack_loader %}`
2. W odpowiednim miejscu w kodzie należy wrzucić bundle'a: `{% render_bundle "<nazwa bundle>" %}`. W wyniku tego wywołania zostaną wygenerowane HTML-owe tagi
`<script>` oraz `<link>` wciągające odpowiednio skompilowany kod JS oraz CSS. Uwaga: są to standarowe tagi HTML-owe i w związku z tym należy przestrzegać
normalnych zasad zaciągania plików js/css (wzorcowo powinno się to robić w sekcji `<head>` pliku HTML).

Dla przykładu, w aplikacji myapp, `asset-defs.ts` zdefiniowane jest następująco:
```
export default {
    bundles: { 
        "some-bundle": ["myscript.ts"]
    }
};
```
w `myscript.ts`:
```
import { memoize } from "lodash";
import { someUtility } from "./utils.ts";
```
Pełna nazwa bundle to `myapp-some-bundle` (to jej należy użyć w template). Należeć do niego będzie zarówno `myscript.ts`, `utils.ts`, jak i kod z `lodash` implementujący funkcję `memoize`. Wystarczy jednak zdefiniować tylko punkt wejściowy/korzeń drzewa zależności. By załączyć skompilowany bundle w template, należy napisać:

```
{% render_bundle "myapp-some-bundle" %}
```

### `rawfiles`
Pliki, które nie zostaną przepuszczone przez proces kompilacji; zamiast tego zostaną po prostu skopiowane do katalogu wyjściowego. Opcja ta służy do pracy z obrazami czy dokumentami (pdf), a także do integracji ze starym systemem opartym o wspomniany wyżej plugin pipeline (szczegóły na końcu artykułu).

`rawfiles` zdefiniowane w `asset-defs.ts` zostaną skopiowane do katalogu o nazwie takiej samej, jak ten, który zawiera `asset-defs.ts`, w katalogu wyjściowym. Dla przykładu, przy następującej definicji `asset-defs.ts` w aplikacji `myapp` (folder aplikacji to `apps/myapp`):
```
export default {
    rawfiles: ["img.jpg", "document.pdf"]
};
```
w katalogu wyjściowym stworzony zostanie katalog o nazwie `myapp` (bo taka jest nazwa katalogu, który zawiera plik `asset-defs.ts`), i do tego katalogu skopiowane zostaną wszystkie `rawfiles`: `compiled_assets/myapp/img.jpg` oraz `compiled_assets/myapp/document.pdf`. By ich później użyć w template, np. by stworzyć bezpośredni odnośnik, należy skorzystać ze `static`: `{% static "myapp/document.pdf" %}`.

### Kompilacja
Podczas kompilacji każdy bundle kompilowany jest do jednego pliku dla każdego typu plików wejściowych. Innymi słowy, pliki .ts należące do jednego bundle'a zostaną skompilowane do jednego pliku .js, zaś pliki .less - do jednego pliku .css. Folderem wyjściowym dla kompilacji jest `compiled_assets` w głównym katalogu projektu. Skompilowane bundle zostaną wrzucone bezpośrednio do tego folderu, zaś rawfiles zostaną wrzucone do folderu o tej samej nazwie jak ten, w którym znajdował się plik `asset-defs.ts`. Innymi słowy, w przypadku opisanym powyżej, plik `file1.jpg` byłby w `compiled_assets/news/file1.jpg` po kompilacji.
**WAŻNE:** do nazwy każdego bundle'a doklejana jest nazwa folderu, w którym znajdował się jego `asset-defs.ts`. Dla przykładu, powyższy bundle nazywałby się tak naprawdę `news-testBundle`. Zasada ta nie dotyczy bundli zdefiniowanych w pliku `asset-defs.ts` w głównym katalogu.

### Uruchamianie kompilacji
tl;dr: uruchom `run server`. Odpali to serwer Django i kompilator assetów naraz. Kompilator assetów będzie rekompilował pliki przy zmianach.

***

**UWAGA:** Opcje podane tutaj są potrzebne wyłącznie do zaawansowanych zastosowań (jak choćby konfiguracja fabfile,
która opisuje, w jaki sposób zbudować produkcyjną wersję assetów); nie będziesz potrzebować ich przy normalnym developmencie.

Kompilację uruchamia się skryptami zdefniowanymi w `package.json`. Dostępne są trzy tryby:
* `yarn devw` - uruchom w trybie developerskim (nie minifikuje, wrzuca sourcemapy, itd) i watchuj pliki (automatyczna rekompilacja przy zmianach; efekt po odświeżeniu strony)
* `yarn dev` - jak wyżej, ale bez watcha (proces zakańcza się po przetworzeniu plików)
* `yarn build` - zbuduj projekt przy ustawieniach produkcyjnych (bez sourcemap, skrypty i style zminifikowane, zoptymalizowane itd)

Skrypt `run.py` w głównym katalogu odpala serwer developerski Django oraz Webpacka w trybie `devw` jak powyżej; tego rozwiązania należy używać przy normalnym developmencie (`run.py` jest zaliasowany na `run` w shellu, wystarczy zatem `run server`).

**(Nie tak ważny) szczegół techniczny**: Django ma wpisane `compiled_assets` w ustawieniu `STATICFILES_DIRS`. Chodzi o to, by:
1. Przy `DEBUG = True` serwer developmentowy serwował pliki z tego katalogu
2. Przy deployu można było standardowo zebrać wszystkie pliki używając `collectstatic`. Wydawałoby się, że prościej byłoby po prostu od razu serwować skompilowane assety z `compiled_assets`, jednak `collectstatic` zbierze także niezbędne statiki z `django.contrib.auth`.

## Stary system `pipeline.py`
Do tej pory korzystaliśmy z systemu opartego o plugin `pipeline`. Jego filozofia jest dość podobna - definiujemy bundle JS-ów i CSS-ów w pliku konfiguracyjnym, a potem wrzucamy je do template'ów. Defnicje można znaleźć w `zapisy/pipeline.py`. Docelowo chcemy pozbyć się tego systemu w zupełności. W tej chwili serwis korzysta jeszcze ze starych skryptów i CSS-ów, zatem wszystkie te pliki znajdują się `<root>/assets/legacy` i są zdefiniowane jako rawfiles w `asset-defs.ts`. Dzięki temu są one kopiowane do katalogu docelowego, a stamtąd serwuje je pipeline.
Zrezygnowaliśmy z niego, bo jest rozwiązaniem znacznie bardziej niszowym niż opisane powyżej; Webpack (i cały oparty o npm ekosystem JS) jest
bardzo powszechnie używany i daje bardzo duże możliwości rozwoju fontendowych aplikacji.

**Integracja ze starym systemem**: Ponieważ proces konwersji template'ów korzystających ze starego systemu pipeline jest dość czasochłonny, opracowaliśmy
przejściowy system, który przepuszcza przez Webpacka te stare pipeline'owe pliki. Korzystamy przy tym z sekcji `rawfiles` w pliku `asset-defs.ts` (zobacz sekcję `Szczegóły`);
wszystkie "stare" assety trzymane są w `<app_root>/assets/legacy/` i kopiowane stamtąd bez zmian do folderu wyjściowego, tj. `compiled_assets` (który, jak napisano wyżej,
wpisany jest do konfiguracji Django jako `STATICFILES_DIRS` (https://docs.djangoproject.com/en/2.1/ref/contrib/staticfiles/), dzięki czemu aplikacja `staticfiles` (w trybie Debug)
lub komenda `collectstatic` (w trybie Release) jest w stanie je później odnaleźć. W pliku `<app_root>/zapisy/pipeline.py` przechowywane są definicje bundle'i (osobno
CSS, osobno JS, w zmiennych odpowiednio `PIPELINE_CSS` i `PIPELINE_JS`), konceptualnie
podobne do systemu używanego z Webpackiem; jednak tutaj nie ma żadnego procesu przetwarzania tych plików poza zbiciem ich w jeden plik. Dla przykładu, mamy w sekcji `PIPELINE_CSS`:
```
'ticketssave': {
    'source_filenames': (
        'css/bootstrap-1.2.0.css',
        'css/main.css',
        'css/fereol.css',
        'css/grade/tickets_save.css'
    ),
    'output_filename': 'css/ticketssave.min.css',
    'extra_context': {
        'media': 'screen,projection',
    },
},
```

bundle ten ładowany jest potem w `tickets_save.html`:
```
{% block styles %}
    {% compressed_css 'ticketssave' %}
{% endblock %}
```

W założeniu chcemy odchodzić od tego systemu, dlatego wszelkie nowe rzeczy frontendowe powinny korzystać z systemu opartego o Webpacka;
konwersja z pipeline do Webpacka ma odbywać się stopniowo, przy okazji refaktorów i dodawania nowych funkcjonalności. Oczywiście,
jeżeli ktoś jest zainteresowany masową konwersją wszystkich _legacy_ assetów z danej aplikacji Django, jest to dobry temat na PR.