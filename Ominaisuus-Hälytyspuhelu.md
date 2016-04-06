# Ominaisuus Hälytyssoitto

* Ominaisuuden vastuuhenkilö: Makekin
* Status Hyväksytty

### Kuvaus

Petcapsule-yksikköön kuuluviin antureihin on mahdollista asettaa raja-arvot, joiden ylittyessä/alittuessa, yksikkö yrittää soittaa rekisteröidylle käyttäjälle ja ilmoittaa raja-arvojen ylittymisestä. 


### Käyttötapaukset (Use Cases)

* [Käyttötapaus Häkin Valvonta 1](KÄYTTÖTAPAUS HÄKIN VALVONTA 1)


### Alustavat käyttäjätarinat (User Storys)

* Käyttäjä haluaa pitää huolta lemmikistään myös poissa ollessaan. Mikäli lemmikin olot eivät ole optimaaliset, käyttäjä haluaa tietää siitä mahdollisimman pian. 

### Käyttöliittymänäkymä/mock

[Petcapsule mockup](https://www.fluidui.com/editor/live/preview/p_528b152c90ca5739466356abfc7029d0.1459332086739)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Petcapsule-yksikön täytyy pystyä soittamaan videopuhelu
* Käyttäjän täytyy olla rekisteröinyt yksikkö itselleen, jotta soitto onnistuu
* Käyttäjän täytyy voida asettaa antureille raja-arvot
* Petcapsule-yksikön täytyy osata muodostaa yhteys, mikäli asetetut raja-arvot ylittyvät
* Huonossa verkossa toimittaessa, soiton sijaan lähetetään vain ilmoitus 

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Yhteyden muodostamista täytyy yrittää maksimissaan 30 sekunnin kuluttua raja-arvojen ylittymisestä
* Antureiden virhemarginaalin täytyy olla alle xx


### Ominaisuuteen liittyvät rajaukset

* Puhelu kulkee internetin kautta, mutta hälytys on mahdollista lähettää myös tekstiviestinä


### Testauksessa huomioitavaa:

* Antureiden toiminta on varmistettava


[Takaisin Vaatimusmäärittelyyn](https://github.com/Haxxori/PetCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely)