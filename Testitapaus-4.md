### Testitapaus ID  : TCID4

  * Testitapauksen suunnittelija: Jarko Miettinen
  * Testitapauksen hyväksyjä: Herra X
  * Luontipvm : 17.03.2016

### Päivityshistoria

* versio 0.1 - 16.03.2017 - Jarko Miettinen - testitapaus luotu

### Testitapauksen kuvaus

Vaihdetaan kieltä opinnäytetyö palvelussa.

### Lähde testille

* [Kielivalinta](Kielivalinta) -ominaisuus
* [Use Case 1](Use-Case-1)
* [Use Case 2](Use-Case-2)
* Vaatimus REQ020

### Alkutilanne (Pre-state): 

* Palvelu täytyy olla avattuna ja käyttäjän kirjautumissivulla

### Testiaskeleet (Test Steps)


| Askel | Toiminto  | Tulos  |
|:-: | :-:|:-:|
| 1. | Klikataan kielen valinta kohdasta englanti | Kieli vaihtuu englanniksi |
| 2. | Kirjaudutaan sisään palveluun | Kielen pitäisi pysyä samana myös kirjautumisen jälkeen |
| 3. | Vaihdetaan kieli ruotsiksi | Kieli vaihtuu ruotsiksi |
| 4. | Siirrytään opinnäytetyön lähetys -osioon | Kielen pitäisi pysyä samana |
| 5. | Lähetetään testi.pdf palveluun | Kielen pitäisi pysyä samana |
| 6. | Vaihdetaan kieli suomeksi | Kieli vaihtuu suomeksi |
| 7. | Siirrytään arviointiosioon | Kielen pitäisi pysyä samana |
| 8. | Arvioidaan testi.pdf | Kielen pitäisi pysyä samana |
 
### Huomioitava testin aikana

* On kiinnitettävä huomiota siihen, että valittu kieli pysyy samana niin kauan, kunnes käyttäjä itse vaihtaa sen

### Testin lopputilanne (End-State)

Kaikki kielivaihtoehdot testattu toimivaksi

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Kielet vaihtuvat oikein ja pysyvät valittuina vaikka sivuilla liikutaan ja käytetään toimintoja
* FAIL: Kieli ei vaihdu, väärä kieli tulee käyttöön, kieli vaihtuu omia aikojaan