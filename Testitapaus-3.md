### Testitapaus ID  : TCID3

  * Testitapauksen suunnittelija: Jarko Miettinen
  * Testitapauksen hyväksyjä: Herra X
  * Luontipvm : 16.03.2016

### Päivityshistoria

* versio 0.1 - 16.03.2017 - Jarko Miettinen - testitapaus luotu

### Testitapauksen kuvaus

Arvostellaan opinnäytetyö palvelussa.

### Lähde testille

* [Arviointi](Arviointi) -ominaisuus
* [Use Case 2](Use-Case-2)
* Vaatimus REQ003

### Alkutilanne (Pre-state): 

* Palveluun täytyy olla kirjautuneena ja palvelussa täytyy olla opinnäytetyö arvioitavana

### Testiaskeleet (Test Steps)


| Askel | Toiminto  | Tulos  |
|:-: | :-:|:-:|
| 1. | Mikäli arvioitavana useampi työ, valitaan haluttu työ ja painetaan "Arvioi"-painiketta | Arviointisivu aukeaa |
| 2. | Valitaan jokaiselta vaakariviltä yksi vaihtoehto kriteerien mukaan | Joka osa-alue on arvioitu |
| 3. | Painetaan "Arvioi"-painiketta | Palvelu antaa kuittauksen onnistuneesta arvioinnista |
 
### Huomioitava testin aikana

* Arviointi voidaan keskeyttää, jolloin luonnollisesti ei kuittausta onnistuneesta arvioinnista

### Testin lopputilanne (End-State)

Opinnäytetyö on arvioitu ja arvio tallennettuna palveluun.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Saadaan kuittaus arvioinnista, ja arviointi löytyy palvelusta täytettynä
* FAIL: Palvelu ei anna kuittausta, arviointi ei tallennu, palvelu antaa kuittauksen keskeneräisestä arvioinnista, palvelu antaa laittaa usean arvosanan samaan osioon