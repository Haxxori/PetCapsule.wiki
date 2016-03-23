### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Haxxori
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - Haxxori - testitapaus luotu

### Testin kuvaus

esim: Testin tarkoitus on katsoa että softa pystyy uudelleen yhdistämään palvelimelle jos jostain syystä yhteys katkeaa. Jos jostain syystä yhteyttä ei saada aikaisiksi, ohjelmaa voidaan käyttää myös offline tilassa.


### Testin tavoite

esim: Tarkistetaan, että palvelun kuormitusaste ei vaikuta liiaksi kirjautumiseen käytettävään aikaan. Kirjatuminen testataan palvelun ollessa eri kuormitusasteilla. Mittaus tehdään käyttäjärajapinnasta.

### Linkit

  * Vaatimus: [REQID10202]() Ohjelma kykenee uudelleen kytkemään itsensä automaattisesti jos yhteys katkeaa   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, katkaistaan yhteys palvelimelle manuaalisesti, tarkastetaan paljonko aikaa kuluu uudelleen kytkennässä

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet ohjelmalle
 1. kirjaudu sisään
 2. katkaise yhteys
 3. anna ohjelman uudelleen kytkeä itsensä jos palvelu on tavoitettavissa, jos ei ajetaan offline tilaan.

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim.
 - Jokainen kirjaantuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia