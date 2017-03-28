### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Ville Halminen  
  * Testitapauksen hyväksyjä: Ville Halminen  
  * Luontipvm : 28.03.2017  

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Ville Halminen - Tapaus luotu  

### Testitapauksen kuvaus

Testataan järjestelmään kirjautumista  

### Lähde testille

Käyttäjän tulee päästä kirjautumaan järjestelmään ennenkuin hän voi arvioida tai palauttaa työtä.  

### Alkutilanne (Pre-state): 

Käyttäjällä pitää olla tunnukset järjestelmään.  

### Testiaskeleet (Test Steps)

|Askel|Mitä tehdään?|Odotettu tulos|  
|:-:|:-:|:-:|  
|Askel 1|Siirrytään opinnäytetyön kirjautumissivulle| Sivu latautuu esille |  
|Askel 2|Käyttäjä syöttää kirjautumistietonsa | Kenttiin tulee syötetyt tiedot |  
|Askel 3|Lähetetään kirjautumistiedot | Tiedot lähtevät |  
|Askel 4|Järjestelmä vertaa saatuja tietoja tietokantaan| Tiedot löytyvät tietokannasta|
|Askel 5|Käyttäjän kirjautuminen hyväksytään|Käyttäjä siirretään päävalikkoon|    

 
 
### Huomioitava testin aikana

* Jos käyttäjä syöttää tietoja liian monesti väärin, tili lukitaan.  

### Testin lopputilanne (End-State)

* Käyttäjä on päävalikossa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Käyttäjä on päässyt päävalikkoon.  
* FAIL: Käyttäjä ei ole syystä tai toisesta päässyt päävalikkoon.  
