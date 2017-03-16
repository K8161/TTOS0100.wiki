### Testitapaus ID  : TCID1

  * Testitapauksen suunnittelija: Jarko Miettinen
  * Testitapauksen hyväksyjä: Herra X
  * Luontipvm : 16.03.2016

### Päivityshistoria

* versio 0.1 - 16.03.2017 - Jarko Miettinen - testitapaus luotu

### Testitapauksen kuvaus

Tiedoston lähettäminen raahaamalla se kansiosta lähetyskentän päälle ja pudottamalla tiedosto.

### Lähde testille

* Tiedostojen lähetys ominaisuus
* Vaatimukset REQ002, REQ004 ja REQ011

### Alkutilanne (Pre-state): 

* Käyttäjän täytyy olla kirjautuneena ja tiedoston lähetys -osiossa

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Raahataan tiedosto "pudota tiedosto tähän" alueelle
 2. Nostetaan sormi hiiren painikkeelta ja pudotetaan tiedosto
 3. Odotetaan hetki (max 60 sek) ja annetaan palvelun miettiä
 4. Palvelu antaa kuittauksen onnistuneesta tiedoston lähetyksestä
 
### Huomioitava testin aikana

* Lähetettävän tiedoston koko tulisi olla rajoitettuna 500MB, tätä isompia tiedostoja palvelun ei tulisi hyväksyä

### Testin lopputilanne (End-State)

Tiedosto on lähetetty palveluun ja valmiina tarkastettavaksi

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Tiedosto siirtyy palveluun ilman ongelmia
* FAIL: Tiedosto ei siirry, tai tiedosto korruptoituu