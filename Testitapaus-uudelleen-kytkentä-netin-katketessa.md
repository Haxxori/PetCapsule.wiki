### Testitapaus ID  : Uudelleen kytkentä yhteyden katketessa

  * Testitapauksen suunnittelija: Haxxori
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - Haxxori - testitapaus luotu

### Testin kuvaus

Testin tarkoitus on katsoa että softa pystyy uudelleen yhdistämään palvelimelle jos jostain syystä yhteys katkeaa. Jos jostain syystä yhteyttä ei saada aikaisiksi, ohjelmaa voidaan käyttää myös offline tilassa.


### Testin tavoite

Tarkistetaan että uudelleen kytkentä toimii automaattisesti ja pyrkii yhdistämään palvelimeen 30 sekunnin aikana. Jos yhteyttä ei saada luotua, voidaan käyttää offline tilaa ja ohjelma pyrkii taustalla ottamaan yhteyden palvelimeen, muuta käyttöä haittaamatta.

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
 * * Näyttö ei saa vilkkua uudelleen kytkennän aikana
 * * Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat. Aika tiedot haetaan palvelimelta.
 * *  

### Testin lopputilanne (End-State)

esim.
 - Jokainen uudelleen kytkentä onnistuu jos verkko on vain saatavilla.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia

[Takaisin Vaatimusmäärittelyyn](https://github.com/Haxxori/PetCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely)