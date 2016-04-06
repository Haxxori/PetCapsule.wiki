### Testitapaus ID  : Rekisteröityminen

  * Testitapauksen suunnittelija: Makekin
  * Testitapauksen hyväksyjä: makekin
 
### Päivityshistoria


* versio 1.0 - Makekin - Testitapaus luotu ja hyväksytty 
*

### Testin kuvaus

Rekisteröityminen käyttämällä eri rekisteröitymisalustoja ja menetelmiä toimii

### Testin tavoite

Tarkistetaan, että kirjautuminen käyttämällä kaikkia alustoja ja rekisteröintimenetelmiä toimii

### Linkit

  * Vaatimus: [Rekisteröinnin vaatimukset](Käyttötapakuvaus Käyttöönotto ja aktivointi) Rekisteröinnin täytyy toimia useilla eri alustoilla  
  * Käyttötapaus: [Käyttötapakuvaus Käyttöönotto ja aktivointi](Käyttötapakuvaus Käyttöönotto ja aktivointi)
  * Ominaisuus: [Rekisteröityminen](Ominaisuus Rekisteröinti)

### Alkutilanne (Pre-state): 

Sovellus on asennettu ja rekisteröitymissivusto auki

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet sovelluksella ja verkkosivuilla, sekä puhelimella, että tietokoneella
 1. Syötä asiakkaan tiedot tyhjiin kenttiin
 2. Palvelimelta tarkistetaan, ettei samannimistä käyttäjää löydy toista
 3. Syötä aktivointikoodi

### Huomioitava testin aikana


 * *Huomioi:* Ilmoittaako tuplakäyttäjästä
 * *Huomioi:* Toimiiko Facebook rekisteröinti
 * *Huomioi:* Kestääkö rekisteröinti yli 5 sec

### Testin lopputilanne (End-State)

 * Jokainen rekisteröinti onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Rekisteröityminen onnistui
FAIL Rekisteröityminen ei onnistunut

[Takaisin Vaatimusmäärittelyyn](https://github.com/Haxxori/PetCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely)