# Use case 1

## Kirjautuminen
Sovellukseen kirjaudutaan koulun antamilla tunnuksilla (Opiskelijatunnus + salasana)

## Käyttötapauksen kuvaus
1. Opiskelija syöttää annettuihin kenttiin käyttäjätunnuksensa ja salasanansa  
2. Järjestelmä vertaa annettuja tietoja tietokannassa oleviin hyväksyttyihin tunnuksiin  
3. Opiskelija siirretään päävalikkoon tunnuksien ollessa oikein  

## Poikkeukset  
1. Salasana tai käyttäjätunnus ei täsmää -> Järjestelmä antaa virheen ja pyytää syöttämään ne uudestaan  
2. Salasana tai käyttäjätunnus on syötetty väärin liian monesti -> Järjestelmä lukitsee tunnuksen x-ajaksi  