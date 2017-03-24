### Testitapaus ID  : TCID5

  * Testitapauksen suunnittelija: Jarko Miettinen
  * Testitapauksen hyväksyjä: Herra X
  * Luontipvm : 17.03.2016

### Päivityshistoria

* versio 0.1 - 16.03.2017 - Jarko Miettinen - testitapaus luotu

### Testitapauksen kuvaus

Jätetään työn arviointi kesken ja testataan tallentuuko arviointi keskeneräisenä.

### Lähde testille

* [Arviointi](Arviointi) -ominaisuus
* [Use Case 2](Use-Case-2)
* Vaatimus REQ003

### Alkutilanne (Pre-state): 

* Palveluun täytyy olla kirjautuneena ja palvelussa täytyy olla opinnäytetyö arvioitavana

### Testiaskeleet (Test Steps)


| Askel | Toiminto  | Tulos  |
|:-: | :-:|:-:|
| 1. | Valitaan testi.pdf ja painetaan Arvioi-painiketta | Siirrytään arviointinäkymään |
| 2. | Arvioidaan ainakin kolme ensimmäistä kohtaa | Opinnäytetyö on osittain arvioitu |
| 3. | Odotetaan 15 minuuttia, tai vaihtoehtoisesti annetaan palvelun olettaa 15 minuutin kuluneen | Arvostelu tallentuu keskeneräisenä |
| 4. | Kirjaudutaan uudelleen palveluun | Palveluun on sisäänkirjauduttu |
| 5. | Siirrytään arviointiosioon | Palvelussa pitäisi näkyä, että testi.pdf opinnäytetyön arviointi on kesken |
| 6. | Painetaan Arvioi-painiketta | Siirytään arviointinäkymään, jossa pitäisi näkyä aiemmin valitut arviot |
 
### Huomioitava testin aikana

* Testaajan on kirjattava muistiin valitsemansa arvioinnit, jotta voi verrata ovatko tallentuneet tiedot oikein

### Testin lopputilanne (End-State)

Opinnäytetyö tallentui onnistuneesti keskeneräisenä, ja arviointia pystyttiin jatkamaan myöhemmin.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Opinnäytetyöarviointi tallentui, valitut vaihtoehdot pysyivät samoina, arviointia pystyi jatkamaan myöhemmin
* FAIL: Arviointi ei tallentunut tai valitut vaihtoehdot olivat eri kuin mitä käyttäjä oli valinnut