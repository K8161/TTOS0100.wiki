# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](Asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](Sidosryhmat-(Stakeholders)-ja-profiilikuvaukset-(Profile-descriptions))
* [Sidosryhmäkuva](Sidosryhmakuva-(Stakeholder-map))
* [Asiakaspolku](Asiakaspolku-(Customer-journey-map))
* [Käyttäjätapaukset](Kayttajatapaukset-(Use-Cases))
* [Yleiset toiminnalliset vaatimukset](Yleiset-toiminnalliset-vaatimukset)
* [Yleiset ei-toiminnalliset vaatimukset](Yleiset-ei-toiminnalliset-vaatimukset)
* [Palvelu MockUp]()
* [Ominaisuudet](Ominaisuudet)
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Tällä hetkellä opinnäytetöiden arviointi on hidas ja vanhanaikainen prosessi, joka hoidetaan käytännössä paperisesti. Asiakkaan mielestä tässä ei ole mitään järkeä, että varsinkaan IT-alan oppilaitoksessa ei osata hyödyntää tietotekniikkaa tässä asiassa. Tarkoituksena on työstää palvelu, jonka avulla korkeakoulujen opinnäytetöiden arviointiprosessi olisi helpompi kaikille osapuolille.

### Palvelukuvaus

Palvelun tavoitteena on toimia opinnäytetyön helppokäyttöisenä arviointipohjana, jossa jokainen arvioitsijaosapuoli voi käydä arvioimassa työn. Arviointien jälkeen opinnäytetyönohjaajien on nähtävä kaikki arvosanat, joiden perusteella päätetään lopullinen arvosana ohjaajien kesken. Palvelun pitää siis pystyä tunnistamaan eri käyttäjät, palveluun pitää voida lähettää tiedostoja, arvioida opinnäytetöitä ja ohjaajien pitää pystyä tarkastelemaan arviointeja.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Jarko Miettinen

## Asiakastarina



Opiskelija Leevi on suorittamassa opintoihinsa kuuluvaa työharjoittelua yrityksessä SuperSoftware. Opinnot ovat kyseistä työharjoittelua ja opinnäytetyötä vaille valmiit, joten Leevi menee puhumaan vastaavalle esimiehelle asiasta. Esimiehellä onkin sopiva projekti valmiina Leeviä varten, joka kuulostaa molempien mielestä hyvältä. Leevi vie asian eteenpäin koulutusvastaavalle, joka hyväksyy opinnäytetyöidean ja valitsee tälle kaksi ohjaajaa.

Aikaa kuluu ja lopulta opinnäytetyö on saatu Leevin mielestä siihen vaiheeseen, että sen kehtaa palauttaa. Leevi lähettää opinnäytetyödokumentaation "Thesis Evaluation Tool" -palveluun (myöhemmin viitattu lyhenteellä TET), josta lähtee tieto automaattisesti koulutusvastaavalle. Koulutusvastaava tarkistaa työn ja hyväksyy sen, hyväksynnän myötä työ lähtee sähköpostitse ohjaajille, oppilaalle, vertaisarvioijalle sekä tilaajalle. Työn mukana tulee linkki TET:iin, jossa on arviointilomake. Arviointilomakkeessa on kirjoitettuna eri vaatimusmäärittelyjä, joista jokainen valitsee mikä kuvaa parhaiten arvioitavaa työtä.

Lopulta jokainen on saanut työn arvioitua ja TET lähettää tästä ilmoituksen ohjaajille. Ohjaajat näkevät palvelun kautta jokaisen antaman arvion, sekä painotetun keskiarvon. Näiden arvioiden perusteella ohjaajat pitävät palaverin ja päättävät lopullisen arvosanan.

Leevi saa opinnäytetyöstä arvosanan ja valmistuu onnellisena valmiina työelämään.


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

Sidosryhmiä tunnistettiin neljä ja jokaisesta laadittiin esimerkkiprofiileja. Kuvaukset löytyvät [täältä.](Sidosryhmat-(Stakeholders)-ja-profiilikuvaukset-(Profile-descriptions))

## Sidosryhmäkuva (Stakeholder map)

Sidosryhmäkuvassa on kuvattu neljä eri sidosryhmää. Ensimmäinen on opiskelijat, toinen on koulun henkilökunta eli koulutusvastaava ja ohjaajat, kolmas on tilaaja ja neljäs potentiaalinen uhka.

![](https://i.imgur.com/9pWW55R.png)

## Asiakaspolku (Customer Journey)

![](https://imgur.com/1iCIB57.png)

##Touchpoint

![](https://imgur.com/b0fiTE7.png)

## Yleiset käyttötapaukset (General Use Cases)

### Use Case 1, opinnäytetyön lähetys

![](https://imgur.com/GL3yGXo.png)

![Tarkempi kuvaus](https://github.com/K8161/TTOS0100/wiki/Use-Case-1)

### Use Case 2, opinnäytetyön arviointi

![](https://imgur.com/GL3yGXo.png)

![Tarkempi kuvaus](Use-Case-2)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Käyttäjän pitää pystyä kirjautumaan palveluun optiman tunnuksilla, mikäli sellaiset on | Mikä osa-alue |
| REQ002 | Käyttäjän pitää pystyä lähettämään tiedostoja palveluun | Mikä osa-alue |
| REQ003 | Opinnäytetyö pitää pystyä arvioimaan palvelussa | Mikä osa-alue |
| REQ004 | Palvelun pitää antaa palaute tiedoston lähettämisen onnistumisesta | Mikä osa-alue | 
| REQ005 | Palvelun pitää antaa palaute arvioinnin loppuunsaattamisesta | Mikä osa-alue |
| REQ006 | Ohjaajien pitää pystyä muokkaamaan osapuolien tietoja | Mikä osa-alue |
| REQ007 | Ohjaajien pitää pystyä vaihtamaan ohjaajaa tai vertaisarvioijaa | Mikä osa-alue | 
| REQ008 | Ohjaajien pitää pystyä luomaan palveluun väliaikaiset tunnukset koulun ulkopuolisille henkilöille | Mikä osa-alue |
| REQ009 | Arvioinnin pitää tapahtua valmiiksi kirjoitetuista vaatimuksista valitsemalla sopiva vaihtoehto | Mikä osa-alue |
| REQ010 | Opinnäytetöitä pitää pystyä poistamaan järjestelmästä | Mikä osa-alue | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)



### Suorituskyky (Performance)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ011 | Palveluun kirjautuminen ei saa kestää yli viittä sekuntia | Suorituskyky |
| REQ012 | Palvelun pitää kestää vähintään tuhannen käyttäjän yhtäaikainen käyttö | Suorituskyky |

### Luotettavuus


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ013 | Palvelun täytyy pystyä varmentamaan koulun henkilökunnan ja opiskelijoiden henkilöllisyys olemassaolevista tietokannoista | Luotettavuus |
| REQ014 | Palvelun täytyy toimia kaikissa yleisimmissä selaimissa | Luotettavuus |
| REQ015 | Palvelun pitää tehdä varmuuskopiot kaikista tiedoista | Luotettavuus |


### Tietoturva


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ016 | Palvelun tulee käyttää salattua https-yhteyttä | Tietoturva |
| REQ017 | Palvelun kautta sähköposteihin lähetettävä opinnäytetyö täytyy lähettää salattuna | Tietoturva |
| REQ018 | Väliaikaiset tunnukset tarkoitettu vain opinnäytetyön tilaajille | Tietoturva |
| REQ019 | Kenelläkään muulla ei valtuuksia muuttaa tietoja kuin ohjaajilla ja koulutusvastaavalla | Tietoturva | 


### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ020 | Palvelussa pitää olla valittavissa suomen ja englannin kieli | Käytettävyys |
| REQ021 | Palvelun pitää lähettää opinnäytetyö sähköpostitse arvioijille | Käytettävyys | 
| REQ022 | Palvelun pitää lähettää arvioijille linkki palveluun | Käytettävyys |
| REQ023 | Sivuston ulkoasun täytyy olla soveltuva värisokeille | Käytettävyys | 


## Palvelu MockUp-prototyyppi


### Kuva prototyypistä


![Prototyyppi](http://i.imgur.com/aZNmjk0.png)

[MockUp Prototyyppi](https://www.fluidui.com/editor/live/preview/p_1Tkafalvlnt1mKM8mfVw7JINuJ7MZaTf.1487320024035)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


