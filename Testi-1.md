## Testitapaus ID : REQ001

    Testitapauksen suunnittelija: Robert Riikonen
    Testitapauksen hyväksyjä: Robert Riikonen
    Luontipvm : 5.4.2017

## Päivityshistoria

    versio 0.1 - 5.4.2017 - Robert Riikonen - testitapaus luotu

## Testitapauksen kuvaus

Palveluun kirjautuminen JAMK:n opiskelijatunnuksella.
## Lähde testille
 [Palveluun kirjautuminen](https://github.com/r00pE/HT01/wiki/K%C3%A4ytt%C3%B6tapaus-1)

## Alkutilanne (Pre-state):

Käyttäjälä tulee olla tunnukset ja olla kirjautumis-sivulla
## Testiaskeleet (Test Steps)
1. Menee palvelun netti-sivuille
2. Painaa kirjaudu-painiketta
3. Syöttää oman käyttäjätunnuksen ja salasanan
4. Kirjautuu palveluun sisään

## Huomioitava testin aikana
Kirjautumisen tulee tapahtua nopeasti. Onnistuneen sisäänkirjauksen jälkeen käyttäjän nimi ilmestyy sivuille
## Testin lopputilanne (End-State)

Käyttäjä ei voinut kirjautua sivuille ilman tunnuksia. 
## Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS
