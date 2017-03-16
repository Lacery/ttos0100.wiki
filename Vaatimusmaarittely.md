# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/Lacery/ttos0100/wiki/Vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/Lacery/ttos0100/wiki/Vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/Lacery/ttos0100/wiki/Vaatimusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/Lacery/ttos0100/wiki/Vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus]()
* [Tuotteen yleisiä vaatimuksia ja rajoituksia](https://github.com/Lacery/ttos0100/wiki/Vaatimusmaarittely#tuotteen-yleisi%C3%A4-vaatimuksia-ja-rajoituksia-general-requirements-and-restrictions)
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus




### Palvelukuvaus
Palvelu on opinnäytetyön arviointiprosessi, joka nykyisellään on valmiusmäärittelyn tilaajan (Karo Saharinen) mielestä liian monimutkainen.


### Vaatimusmäärittelytyön tilaaja
Karo Saharinen, JAMK:in IT-Instituutin Kyberturvallisuusalan koulutusalavastaava


### Vaatimusmäärittelyn toimittaja
Minä itse, Ville Halminen

## Asiakastarina

Onni Opiskelija on aloittamassa opinnäytetyönsä tekoa ja hän pyytää Ohjaavalta opettajaltaan käyttäjätunnuksia opinnäytetyön arviointipalveluun. Pasi Parasopettaja antaa hänelle tunnukset palveluun ja Onni rekisteröityy sinne, määrittää itsellee arvioijat (Pasi Parasopettaja, Tuure Toistaitoinen) ja kirjaa heidän tietonsa omiksi arvioijikseen. Onni tekee työnsä valmiiksi Pasi Parasopettajan ja Matti Melkeinhyvän ohjauksella ja kun Pasi on sitä mieltä että Onnin työ on tarpeeksi hyvä arvioitavaksi, hän merkitsee palvelussa että Onnin työn voi nyt arvioida. Pasi arvioi työn itse, Onni tekee itsearvioinnin ja Tuure Toistaitoinen tekee vertaisarvioinnin, jonka jälkeen työ etenee koulutuslautakuntaan jossa työ arvioidaan lopullisesti.


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
### Sidosryhmät
#### Opiskelijat, jotka tekevät opinnäytetyötä
[Onni Opiskelija](https://github.com/Lacery/ttos0100/wiki/Profiili-1)  
[Tuure Toistaitoinen](https://github.com/Lacery/ttos0100/wiki/Profiili-2)
#### Ohjaava opettaja 1
[Pasi Parasopettaja](https://github.com/Lacery/ttos0100/wiki/Profiili-3)
#### Ohjaava opettaja 2
[Matti Melkeinhyvä](https://github.com/Lacery/ttos0100/wiki/Profiili-4)
#### Koulutusalavastaava
[Karo Saharinen](https://github.com/Lacery/ttos0100/wiki/Profiili-5)
#### Vertaisopiskelija/vertaisarvioija
[Ville Vertaisarvioija](https://github.com/Lacery/ttos0100/wiki/Profiili-6)




## Sidosryhmäkuva (Stakeholder map)



![](http://i.imgur.com/6IOPWgS.png)

## Asiakaspolku (Customer Journey)



![](http://i.imgur.com/h7xw1qc.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)


| Id | Vaatimuksen kuvaus |  
|:-:|:-:|   
| FR01| Pitää pystyä kirjautumaan koulun tunnuksilla |   
| FR02| Opinnäytetyön tilan on oltava näkyvissä joka vaiheessa |  
| FR03| Pitää pystyä näkemään ketkä ovat arvioineet työn |    
| FR04| Jonkun tiedon päivittyessä olennaisesti (esim. arviointi suoritettu) ilmoitetaan asianosaisille |  
| FR05| Kirjautumisen epäonnistuessa annetaan varoitus esim. 5 kertaa ennenkuin "tili" lukitaan |  
| FR06| On oltava kalenteri josta näkee milloin muutoksia on tehty |  
| FR07| Palvelu on auki 06-24, loppu 6h on varattu käyttökatkoille ja päivityksille |  
| FR08| Kun jokin osapuoli on suorittanut arvioinnin tai hylännyt sen, voi hän jättää kommentin työn yhteyteen |  
| FR09| Opiskelija syöttää arvioijien tiedot, jotka arvioijat vahvistavat itse |  
| FR10| Koulutusvastaavan pitää pystyä muokkaamaan ohjaajia |  

FR = Functional Requirements  
  
| Id | Vaatimuksen kuvaus |  
|:-:|:-:|  
| NFR01| Käyttäjätilit poistuvat 12kk viimeisen kirjautumisen jälkeen |  
| NFR02| Tietokannan pitää päivittyä reaaliaikaisesti |  
| NFR03| Kielenä suomi, englanti, ruotsi |  
| NFR04| Järjestelmä kirjaa käyttäjän ulos 30min idlauksen jälkeen |  
| NFR05| Opiskelijan lähettäessä työn arvioitavaksi hän voi perua lähettämisen jos huomaa että muutoksille on vielä tarvetta |  
| NFSR01| Käyttäjien ei tule päästä käsiksi tietoihin jotka eivät heille kuulu |  
| NFSR02| Käyttäjätilinä käytetään koulun opiskelijatunnusta, mutta pääsy opinnäytetyön arviointiohjelmaan pitää erikseen hakea ohjaavan opettajan kautta |  
| NFPR01| Palvelun pitää pystyä isännöimään 500 henkilöä samanaikaisesti |  
| NFPR02| Palvelu isännöidään korkeakoulun verkossa (Esim LabraNet) |  
 
NFR = Non-Functional Requirements  
NFSR = Non-Functional Security Requirements  
NFPR = Non-Functional Performance Requirements


## Yleiset käyttötapaukset (General Use Cases)



![](http://i.imgur.com/xDG5ncW.png)


## Palvelu MockUp-prototyyppi




![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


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

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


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


