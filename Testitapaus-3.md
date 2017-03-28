### Testitapaus ID  : TCID3333  

  * Testitapauksen suunnittelija: Ville Halminen  
  * Testitapauksen hyväksyjä: Ville Halminen  
  * Luontipvm : 28.03.2017  

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Ville Halminen - Tapaus luotu  

### Testitapauksen kuvaus

Testataan työn toimivuus eri kielillä.     

### Lähde testille

Järjestelmän vaatimuksena on että se toimii suomeksi, englanniksi ja ruotsiksi.      

### Alkutilanne (Pre-state): 

Käyttäjällä tulee olla toimivat tunnukset järjestelmään.      

### Testiaskeleet (Test Steps)

|Askel|Mitä tehdään?|Odotettu tulos|  
|:-:|:-:|:-:|  
|Askel 1|Opiskelija kirjautuu palveluun| Valikkosivu latautuu esille |  
|Askel 2|Käyttäjä valitsee kieleksi englannin | Kieli muuttuu englanniksi |  
|Askel 3|Käyttäjä käy läpi valikon eri sivut | Kieli on muuttunut englanniksi kaikilla sivuilla |  
|Askel 4|Käyttäjä valitsee kieleksi ruotsin| Kieli muuttuu ruotsiksi|  
|Askel 5|Käyttäjä käy läpi valikon eri sivut | Kieli on muuttunut ruotsiksi kaikilla sivuilla |  
|Askel 6|Käyttäjä valitsee kieleksi jälleen suomen| Kieli muuttuu suomeksi |  
|Askel 7|Käyttäjä käy läpi valikon eri sivut| Kieli on muuttunut suomeksi kaikilla sivuilla|  

 
 
### Huomioitava testin aikana

* Aloituskielenä on oletusarvoisesti englanti     

### Testin lopputilanne (End-State)

* Kielen vaihtaminen toimii kaikilla eri järjestelmän sivuilla.    

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Kieli vaihtuu vaihdettaessa.     
* FAIL: Kieli ei jostain syystä vaihdu.   
