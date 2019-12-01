## Overview
W Zapisach korzystamy z TypeScriptu i less/sass + frameworków jak vue.js czy React. Kompilacja _assetów_ do formatu nadającego się dla przeglądarki (JS zminifikowany i złożony do jednego pliku, less/sass -> CSS) odbywa się przy użyciu [Webpacka](http://webpack.github.io/). Webpack uruchamiany jest w ramach [node.js](http://nodejs.org/). Dzięki temu procesowi:
1. Możemy korzystać z technologii przyjemniejszych niż te natywnie dostępne w przeglądarkach (czysty ES6/CSS)
2. Nie trzeba się nadmiernie przejmować przy używaniu nowych technologii; wszystkie cztery nowoczesne przegląradki (Edge, Safari, Chrome, FF) powinny sobie radzić z naszym frontowym kodem spokojnie do kilku wersji wstecz. Jeżeli nie używa się nadmiernie zaawansowanych funkcjonalności (_WebSocket_, _WebWorker_) jest spora szansa, że uda się również na IE 10/11.

## Motywacja
System staticfiles w Django jest dziś naszym zdaniem niewystarczający do komfortowej pracy nad aplikacjami działającymi w przeglądarkach, ponieważ w Django te pliki faktycznie są statyczne - ich obsługa zasadzie ogranicza się do kopiowania pomiędzy folderami. Istnieje projekt [pipeline](https://django-pipeline.readthedocs.io/en/latest/), ale jest to dość niszowa opcja: brak dobrze działającego wsparcia dla TypeScriptu (trzeba to robić samemu), korzystanie z vue.js prawdopodobnie w ogóle nie byłoby możliwe. Webpack jest znacznie bardziej popularnym i w związku z tym kompletnym rozwiązaniem.

## Terminologia
Nazwa "pliki statyczne", choć rozpowszechniona w Django, wydaje się być o tyle nietrafna, że, jak wspomniano wyżej, te pliki nie są statyczne i wymagają procesu kompilacji. W związku z tym będą one tutaj nazywane zbiorczo _assetami_.

## Integracja z Django: szybki przegląd
(W zasadzie) nie korzystamy z systemu _staticfiles_ wbudowanego w Django.
Zamiast tego w folderach aplikacji trzymamy foldery `assets`, a Webpack znajduje je i kompiluje, tak jak opisano powyżej.
Integrację zapewnia paczka [`django-webpack-loader`](https://github.com/ezhome/django-webpack-loader).
Korzystanie z niej jest proste:
1. definiujemy nasze _bundles_ w pliku `asset-defs.ts` danej aplikacji (dla przykładu - `news`)
2. w pliku HTML ładujemy zdefiniowany przez `django-webpack-loader` _template tag_: `{% load render_bundle from webpack_loader %}`.
3. przy pomocy taga wczytujemy _bundle_ w następujący sposób: `{% render_bundle "news-testBundle" %}`.
   Wygenerowane zostaną wówczas tagi `<script>` i `<style>`, które wczytają nasze skompilowane _assety_.
   (Szczegółowe wyjaśnienie poniżej)


## Szczegóły
Webpack jest dość niskopoziomowym systemem i sam nie narzuca żadnej konwencji; w związku z tym system opisany poniżej jest zaprojektowany przez nas. Jeżeli pojawi się jakaś propozycja ulepszenia go, można to bez problemu zrobić.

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
    "file1.jpg"
  ],
};
```

Eksportujemy (jako `default export`) obiekt zawierający klucze `bundles` oraz `rawfiles`. Ścieżki podane w obu tych obiektach mogą być absolutne lub relatywne. W tym drugim przypadku zakłada się, że odnoszą się one do folderu o nazwie `assets`, który znajduje się w tym samym katalogu, co plik `asset-defs.ts`. Poniżej podano objaśnienie obu sekcji.

### `bundles`
_Bundle_ to nic innego jak zbiór plików .ts, .less czy .css. `bundles` to obiekt, w którym kluczami są nazwy _bundle_'i, zaś wartościami tablice plików składających się na dany _bundle_. Do tablicy wystarczy wpisać tylko _entry points_ (punkty wejściowe); wszystkie pliki importowane pośrednio lub bezpośrednio przez jakikolwiek punkt wejściowy zostaną automatycznie dodane do _bundle_. Do nazwy _bundle_ zostanie dodana z przodu nazwa aplikacji Django, do której ten _bundle_ należy, oraz myślnik (`-`).

_Bundle_ można potem wczytać w szablonie Django w następujący sposób:
1. Należy załadować (oczywiście tylko raz w danym pliku) odpowiedni tag: `{% load render_bundle from webpack_loader %}`
2. W odpowiednim miejscu w kodzie należy wczytać _bundle_: `{% render_bundle "<nazwa bundle>" %}`. W wyniku tego wywołania zostaną wygenerowane tagi HTML
`<script>` oraz `<link>` wczytujące odpowiednio skompilowany kod JS oraz CSS. Uwaga: są to standarowe tagi HTML i w związku z tym należy przestrzegać
normalnych zasad ich umieszczania w kodzie (wzorcowo powinno się to robić w sekcji `<head>` pliku HTML).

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
Pełna nazwa _bundle_ to `myapp-some-bundle` (to jej należy użyć w szablonie Django). Należeć do niego będzie zarówno `myscript.ts`, `utils.ts`, jak i kod z `lodash` implementujący funkcję `memoize`. Wystarczy jednak zdefiniować tylko punkt wejściowy/korzeń drzewa zależności. By załączyć skompilowany _bundle_ w template, należy napisać:

```
{% render_bundle "myapp-some-bundle" %}
```

### `rawfiles`
Pliki, które nie wymagają przetwarzania w ramach procesu kompilacji; zamiast tego zostaną po prostu skopiowane do katalogu wyjściowego. Opcja ta służy do pracy z obrazami czy dokumentami (pdf), a także do integracji ze starym systemem opartym o wspomniany wyżej plugin pipeline (szczegóły na końcu artykułu).

`rawfiles` zdefiniowane w `asset-defs.ts` zostaną skopiowane do katalogu o nazwie takiej samej, jak ten, który zawiera `asset-defs.ts`, w katalogu wyjściowym. Dla przykładu, przy następującej definicji `asset-defs.ts` w aplikacji `myapp` (folder aplikacji to `apps/myapp`):
```
export default {
    rawfiles: ["img.jpg", "document.pdf"]
};
```
w katalogu wyjściowym stworzony zostanie katalog o nazwie `myapp` (bo taka jest nazwa katalogu, który zawiera plik `asset-defs.ts`), i do tego katalogu skopiowane zostaną wszystkie `rawfiles`: `compiled_assets/myapp/img.jpg` oraz `compiled_assets/myapp/document.pdf`. By ich później użyć w szablonie, np. by stworzyć bezpośredni odnośnik, należy skorzystać ze `static`: `{% static "myapp/document.pdf" %}`.

### Kompilacja
Podczas kompilacji każdy _bundle_ kompilowany jest do jednego pliku dla każdego typu plików wejściowych. Innymi słowy, pliki `.ts` należące do jednego _bundle_ zostaną skompilowane do jednego pliku `.js`, zaś pliki `.less` - do jednego pliku `.css`. Folderem wyjściowym dla kompilacji jest `compiled_assets` w głównym katalogu projektu. Skompilowane _bundles_ zostaną wypisane bezpośrednio do tego folderu, zaś rawfiles zostaną skopiowane do folderu o tej samej nazwie jak ten, w którym znajdował się plik `asset-defs.ts`.

**WAŻNE:** jak wspominano wcześniej, do nazwy każdego _bundle_ dodawana jest z przodu nazwa folderu, w którym znajdował się jego `asset-defs.ts`. Dla przykładu: aplikacja `news` określa w `asset-defs.ts` _bundle_ o nazwie `main`; jego pełna nazwa, której należy użyć w szablonie, to `news-main`. Zasada ta nie dotyczy _bundle_ zdefiniowanych w pliku `asset-defs.ts` w głównym katalogu.

### Uruchamianie kompilacji
Wykonaj polecenie `run server`. Uruchomi to serwer Django i kompilator assetów naraz. Kompilator assetów automatycznie wykryje wszelkie zmiany i przeprowadzi ponowną kompilację tylko zmienionego kodu, co z reguły trwa nie dłużej, niż 1-2 sekundy.

***

#### Informacje szczegółowe

**UWAGA:** Opcje podane tutaj są potrzebne wyłącznie do zaawansowanych zastosowań (jak choćby konfiguracja fabfile,
która opisuje, w jaki sposób zbudować produkcyjną wersję assetów); do użytku standardowego nie ma potrzeby zapoznawać się z nimi.

Kompilację uruchamia się skryptami zdefniowanymi w `package.json`. Dostępne są trzy tryby:
* `yarn devw` - uruchom w trybie _development_ (brak minifikacji i optymalizacji, generowanie [_sourcemap_](https://developer.mozilla.org/en-US/docs/Tools/Debugger/How_to/Use_a_source_map)), tryb _watch_ (automatyczna, inkrementalna kompilacja przy wykryciu zmian w plikach)
* `yarn dev` - jak wyżej, ale bez trybu _watch_ (proces kompilatora kończy pracę się po przetworzeniu plików)
* `yarn build` - skompiluj projekt przy ustawieniach produkcyjnych (brak sourcemap, minifikacja oraz optymalizacja skryptów i styli)

Skrypt `run.py` w głównym katalogu uruchamia serwer Django oraz Webpack w trybie `devw` jak powyżej; tego rozwiązania należy używać przy codziennej pracy (w pliku `env/bash_setup.sh` dodano _alias_ `run` -> `run.py`, zatem wystarczy polecenie `run server`).

**Szczegół implementacyjny**: W settings.py `STATICFILES_DIRS` ustawione jest na `compiled_assets`. Chodzi o to, by:
1. Przy `DEBUG = True` serwer Django odczytywał i udostępniał skompilowane _assety_ z tego katalogu
2. Podczas _deploy_ za pomocą `fabfile.py` można było standardowo zebrać wszystkie pliki używając `collectstatic`. Warto zwrócić uwagę, że nie można po prostu ustawić `STATIC_ROOT` na `compiled_assets`, bo istnieją również inne pliki statyczne z aplikacji wbudowanych w Django, np. `contrib.auth`. Dlatego niezbędne jest uruchomienie `collectstatic`, które pozbiera pliki zarówno z `compiled_assets`, jak i pozostałych aplikacji w systemie, i zbierze je w jednym miejscu.

## Stary system `pipeline.py`
Do tej pory korzystaliśmy z systemu opartego o plugin `pipeline`. Jego filozofia jest dość podobna - definiujemy _bundle_ JS i CSS w pliku konfiguracyjnym, a potem wczytujemy je w szablonach. Defnicje można znaleźć w `zapisy/pipeline.py`. Docelowo chcemy pozbyć się tego systemu w zupełności. W tej chwili serwis korzysta jeszcze ze starych skryptów i styli CSS, zatem wszystkie te pliki znajdują się `<root>/assets/legacy` i są zdefiniowane jako `rawfiles` w `asset-defs.ts`. Dzięki temu są one kopiowane do katalogu docelowego, a stamtąd 'serwuje' je pipeline.
Zrezygnowaliśmy z niego, bo jest rozwiązaniem znacznie bardziej niszowym niż opisane powyżej; Webpack (i cały oparty o npm ekosystem JS) jest
bardzo powszechnie używany i daje bardzo duże możliwości rozwoju fontendowych aplikacji.

**Integracja ze starym systemem**: Ponieważ proces konwersji szablonów HTML korzystających ze starego systemu pipeline jest dość czasochłonny, opracowaliśmy
przejściowy system, który korzysta z opcji `rawfiles` w `asset-defs.ts` (zobacz sekcję `Szczegóły`);
wszystkie "stare" assety trzymane są w `<app_root>/assets/legacy/` i kopiowane stamtąd bez zmian do folderu wyjściowego, tj. `compiled_assets` (który, jak napisano wyżej,
wpisany jest do konfiguracji Django jako `STATICFILES_DIRS` (https://docs.djangoproject.com/en/2.1/ref/contrib/staticfiles/), dzięki czemu aplikacja `staticfiles` (w trybie Debug)
lub komenda `collectstatic` (w trybie Release) jest w stanie je później odnaleźć. W pliku `<app_root>/zapisy/pipeline.py` przechowywane są definicje _bundle_'i (osobno
CSS, osobno JS, w zmiennych odpowiednio `PIPELINE_CSS` i `PIPELINE_JS`). Rola tego pliku podobna jest do `asset-defs.ts`, jednak tutaj nie ma żadnego procesu przetwarzania JS oraz CSS poza konkatenacją do jednego pliku wyjściowego. Dla przykładu, mamy w sekcji `PIPELINE_CSS`:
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

_bundle_ ten wczytywany jest potem w `tickets_save.html`:
```
{% block styles %}
    {% compressed_css 'ticketssave' %}
{% endblock %}
```

W założeniu chcemy odchodzić od tego systemu, dlatego nowy kod _frontend_ powinien korzystać z systemu opartego o Webpacka;
przejście z pipeline do Webpacka ma odbywać się stopniowo, przy okazji pracy z istniejącym kodem i dodawania nowych funkcjonalności. Oczywiście,
jeżeli ktoś jest zainteresowany przeniesieniem wszystkich _legacy_ assetów z danej aplikacji Django do nowego systemu, jest to dobry temat na PR.