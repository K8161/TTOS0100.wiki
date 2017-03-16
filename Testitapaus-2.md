### Testitapaus ID  : TCID2

  * Testitapauksen suunnittelija: Jarko Miettinen
  * Testitapauksen hyväksyjä: Herra X
  * Luontipvm : 16.03.2016

### Päivityshistoria

* versio 0.1 - 16.03.2017 - Jarko Miettinen - testitapaus luotu

### Testitapauksen kuvaus

Palveluun yritetään lähettää liian suurta tiedostoa.

### Lähde testille

* * [Tiedostojen lähetys](Tiedostojen-lähetys) ominaisuus
* Vaatimus REQ025

### Alkutilanne (Pre-state): 

* Käyttäjän täytyy olla kirjautuneena ja tiedoston lähetys -osiossa

### Testiaskeleet (Test Steps)


| Askel | Toiminto  | Tulos  |
|:-: | :-:|:-:|
| 1. | Painetaan "Valitse tiedosto" -painiketta | Resurssienhallintaikkuna aukeaa |
| 2. | Etsitään tiedosto testfile.zip, joka on kooltaan 3gb ja painetaan ok | Tiedostoa ruvetaan siirtämään palveluun |
| 3. | Odotetaan hetki (max 60 sek) ja annetaan palvelun miettiä | Tiedosto siirtyy palveluun |
| 4. | Palvelu ilmoittaa liian suuresta tiedostosta | Tiedostoa ei siirretty palveluun |
 
### Huomioitava testin aikana

* Voidaan kokeilla myös eri tiedostopäätteillä ja eri kokoisilla tiedostoilla

### Testin lopputilanne (End-State)

Tiedostoa ei lähetetty palveluun, vaan annettiin ilmoitus liian suuresta tiedostosta

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Tiedosto ei siirry palveluun
* FAIL: Tiedosto siirtyy palveluun, palvelu jumiutuu tai palvelu kaatuu