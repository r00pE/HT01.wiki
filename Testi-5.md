## Testitapaus ID : REQ005

* Testitapauksen suunnittelija: Robert Riikonen
* Testitapauksen hyväksyjä: Robert Riikonen
* Luontipvm : 5.4.2017

## Päivityshistoria

* versio 0.1 - 5.4.2017 - Robert Riikonen - testitapaus luotu

## Testitapauksen kuvaus

Tietoturvan kannalta on tärkeää että palvelusta kirjautuu ulos automaattisesti jos ei ole käyttänyt sivua tiettyyn aikaan. Tämä ominaisuus on erittäin tärkeä jos palvelua käyttää yleisillä tietokoneilla esim. koulussa.
## Lähde testille
REQ003 	Automaattinen uloskirjautuminen tietyn ajan käyttämättömyyden jälkeen

## Alkutilanne (Pre-state):

Käyttäjälä tulee olla tunnukset ja olla kirjautumis-sivulla
## Testiaskeleet (Test Steps)
1. Käyttäjä kirjautuu palveluun
2. Jättää sivun auki eikä tee mitään
3. 30min kuluttua tulee ilmoitus että käyttäjä kirjataan ulos 30s sisällä jos ei tee mitään
4. Käyttäjä ei tee mitään ja hänet kirjataan ulos
5. Tehdään uudestaan kohdat 1-3
6. Nyt kun tulee 30s ilmoitus liikutetaan hiirtä 
7. Käyttäjä pysyy kirjautuneena palveluun
## Testin lopputilanne (End-State)

Käyttäjä kirjautui ulos palvelusta määrätyn ajan jälkeen. Myöskin jos halusi pysyä sivuilla sekin toiminto toimi 
## Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS
