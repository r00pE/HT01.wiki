## Testitapaus ID : REQ002

* Testitapauksen suunnittelija: Robert Riikonen
* Testitapauksen hyväksyjä: Robert Riikonen
* Luontipvm : 5.4.2017

## Päivityshistoria

* versio 0.1 - 5.4.2017 - Robert Riikonen - testitapaus luotu

## Testitapauksen kuvaus

Palveluun kirjautuminen JAMK:n opiskelijatunnuksella.
## Lähde testille
[Salasanan palautus](https://github.com/r00pE/HT01/wiki/K%C3%A4ytt%C3%B6tapaus-2)

## Alkutilanne (Pre-state):

Käyttäjä saa linkin s-postiin salasanan vaihtoon jos sitä pyytää/tarvitsee
## Testiaskeleet (Test Steps)
1. Käyttäjä ei muista salasanaansa
2. Käyttäjää pyydetään kirjoittamaan rekisteröityessä antamansa s-posti
3. Käyttäjä saa linkin s-postiinsa uuden salasanan luomiseen
4. Käyttäjä tekee uuden salasanan ja pääsee kirjautumaan palveluun

## Huomioitava testin aikana
Palvelun ilmoitettava että 5 epäonnistuneen kirjautumisen jälkeen tunnus lukitaan
## Testin lopputilanne (End-State)

Käyttäjä sai linkin uuden salasanan luomiseen
## Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS
