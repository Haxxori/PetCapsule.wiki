### Testitapaus ID  : Häkinvalvonta

  * Testitapauksen suunnittelija: Makekin
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 26.06.2015 - Makekin - testitapaus luotu

### Testin kuvaus

Testataan, että olosuhteiden muuttuessa yli asetettujen rajojen, Petcapsule-yksikkö yrittää ottaa automaattisesti yhteyttä omistajaan.  

### Testin tavoite

Tarkistetaan, että olosuhteiden muuttuessa ennalta asetettujen rajojen yli, laite todella ottaa yhteyttä rekisteröidyn käyttäjän matkapuhelimeen. Testi tehdään optimiolosuhteissa ja samalla tarkistetaan sensoreiden kalibrointi. 

### Linkit

  * Vaatimus: [REQID10202](https://github.com/Haxxori/PetCapsule/wiki/Vaatimukset-ominaisuudet) Mikäli hälytysrajat ylittyy, Petcapsule-yksikkö yhdistää puhelun rekisteröidylle käyttäjälle   
  * Käyttötapaus: [Häkin valvonta käyttötapaus 1](https://github.com/Haxxori/PetCapsule/wiki/H%C3%A4kin-valvonta--k%C3%A4ytt%C3%B6tapakuvaus-1) Häkin valvonta käyttötapakuvaus 1
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

Petcapsule-yksikkö on rekisteröitynä ja yhdistettynä. Yksikköön on asetettu tietyt raja-arvot, joihin vaikutetaan ulkopuolelta. Sensorien toiminta varmistetaan erillisellä mittauslaitteistolla.

### Testiaskeleet (Test Steps)

1. Muokataan yksikön sisäistä lämpötilaa
2. Palautetaan muutokset
3. Muokataan toista mitattavaa arvoa
4. Toistetaan kaikille mitattaville arvoille
5. Testataan eri kombinaatioilla


### Huomioitava testin aikana

* *Huomioi:* Yhteyden tulee olla muodostettu onnistuneesti
* *Huomioi:* Rekisteröinti tulee olla suoritettu onnistuneesti
* *Huomioi:* Raja-arvot täytyy olla asetettu oikein

### Testin lopputilanne (End-State)

Yksikkö suoritti soitot onnistuneesti jokaisella muutoksella. 

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Yksikkö rekisteröi sensoreiden arvojen muutoksen ja suorittaa soiton
FAIL Yksikkö ei rekisteröi sensoreiden arvojen muutosta
FAIL Yksikkö rekisteröi sensoreiden arvojen muutoksen, mutta ei suorita soittoa.

[Takaisin Vaatimusmäärittelyyn](https://github.com/Haxxori/PetCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely)