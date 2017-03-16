### Testitapaus ID  : TCID1

  * Testitapauksen suunnittelija: Jarko Miettinen
  * Testitapauksen hyväksyjä: Herra X
  * Luontipvm : 16.03.2016

### Päivityshistoria

* versio 0.1 - 16.03.2017 - Jarko Miettinen - testitapaus luotu

### Testitapauksen kuvaus

Tiedoston lähettäminen raahaamalla se kansiosta lähetyskentän päälle ja pudottamalla tiedosto.

### Lähde testille

* [Tiedostojen lähetys](Tiedostojen-lähetys) -ominaisuus
* Vaatimus REQ024

### Alkutilanne (Pre-state): 

* Käyttäjän täytyy olla kirjautuneena ja tiedoston lähetys -osiossa

### Testiaskeleet (Test Steps)


| Askel | Toiminto  | Tulos  |
|:-: | :-:|:-:|
| 1. | Raahataan tiedosto "pudota tiedosto tähän" alueelle | Tiedosto on pudotettavalla alueella |
| 2. | Nostetaan sormi hiiren painikkeelta ja pudotetaan tiedosto | Tiedostoa ruvetaan siirtämään palveluun |
| 3. | Odotetaan hetki (max 60 sek) ja annetaan palvelun miettiä | Tiedosto siirtyy palveluun |
| 4. | Palvelu antaa kuittauksen onnistuneesta tiedoston lähetyksestä | Tiedosto on palvelussa |
 
### Huomioitava testin aikana

* Ei erityistä huomioitavaa

### Testin lopputilanne (End-State)

Tiedosto on lähetetty palveluun ja valmiina tarkastettavaksi

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Tiedosto siirtyy palveluun ilman ongelmia
* FAIL: Tiedosto ei siirry, tai tiedosto korruptoituu