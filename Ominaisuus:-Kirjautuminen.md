# Kirjautuminen  
Ominaisuuden vastuuhenkilö: Tietokannan/järjestelmän ylläpitäjä(t)  

## Kuvaus ominaisuudesta  
Opiskelija tai opettaja kirjautuu järjestelmään annettuilla tunnuksilla päästäkseen palauttamaan/arvioimaan työtä. 

## Ominaisuuteen liittyvä käyttötapaus

* [Use case 1](https://github.com/Lacery/ttos0100/wiki/Use-case-1)

## Mockup-kuva kirjautumisesta  

![](http://i.imgur.com/iIKOiR5.png)

## Ominaisuuteen liittyvät vaatimukset  
1. Pitää pystyä kirjautumaan koulun tunnuksilla  
2. Kirjautumisen epäonnistuessa annetaan varoitus esim. 5 kertaa ennenkuin "tili" lukitaan  
3. Palvelu on auki 06-24, loppu 6h on varattu käyttökatkoille ja päivityksille  
4. Käyttäjätilit poistuvat 12kk viimeisen kirjautumisen jälkeen  
5. Järjestelmä kirjaa käyttäjän ulos 30min idlauksen jälkeen  
6. Käyttäjien ei tule päästä käsiksi tietoihin jotka eivät heille kuulu  