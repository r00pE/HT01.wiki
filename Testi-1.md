## Testitapaus ID : REQ001

    Testitapauksen suunnittelija: Robert Riikonen
    Testitapauksen hyväksyjä: Robert Riikonen
    Luontipvm : 5.4.2017

## Päivityshistoria

    versio 0.1 - 5.4.2017 - Robert Riikonen - testitapaus luotu

## Testitapauksen kuvaus

Palvelun englanninkielisen version toimivuuden testaaminen. Samalla kartoitetaan käännösvirheitä.
## Lähde testille

REQ010: Palvelun täytyy toimia myös englanniksi
## Alkutilanne (Pre-state):

Palvelun suomenkielisen version tulee olla valmiina ja testattuna.
## Testiaskeleet (Test Steps)

    Kirjaudu palveluun
    Vaihda kieli englanniksi siihen tarkoitetulla nappulalla
    Kokeile kirjautumista eri tunnuksilla
    Kokeile testiopinnäytetyön lataamista sivulle
    Kokeile arvioiden lähettämistä palvelussa
    Varmista, että näistä tulee sähköposti- sekä tekstiviesti-ilmoitus

## Huomioitava testin aikana

Mikäli testauksen aikana löytyy käännösvirheitä, tulee ne ilmoittaa kehittäjille.
## Testin lopputilanne (End-State)

Palvelu toimii myös englanninkielisellä versiolla ja mahdolliset käännösvirheet on toimitettu kehittäjille.
## Testin "tuomio"/tulos (Pass/Fail Criteria):

*PASS:
