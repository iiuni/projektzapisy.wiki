## [Generowanie tokenów](http://www.django-rest-framework.org/api-guide/authentication/#generating-tokens)

- przez admina: TODO
- przez konsolę: `./manage.py drf_create_token <username>`


## Użycie
W żądaniach trzeba dołączać nagłówek `Authorization` z wartością `Token <token>`

Przykład: `Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b`