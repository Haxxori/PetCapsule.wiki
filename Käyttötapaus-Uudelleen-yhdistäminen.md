## KÄYTTÖTAPAUS Uudelleen yhdistäminen

Järjestelmä kykenee uudelleen yhdistämään itsensä automaattisesti jos yhteys katkeaa.


###Laatija	Timo hentunen.

  * 2.2.2016 / Versio1
  * Prosessi	Uudelleen yhdistäminen.
  
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	Käyttäjä	Luku- ja kirjoitusoikeudet
  * rooli 2	Lemmikki	
  * rooli 3	Tietokanta	Kaikki oikeudet

### Esitiedot/ehdot	
	
  * Käyttäjä on kirjautunut järjestelmään omilla tunnuksillaan. Yhteys katkeaa satunnaisesta syystä.
  * Sovellus pyrkii automaattisesti yhdistämään takaisin verkkoon.
  * Sovellusta voi käyttää offline tilassa.

### Käyttötapauksen kuvaus

  * 1	Esim. Käyttäjä avaa kännykkä sovelluksen. Automaattinen kirjautuminen mikä muistaa käyttäjän laitteen.
  * 2	Esim. Käyttäjä tekee muutoksia ja yhteys katkeaa.
  * 3   Esim. Sovellus hakee uudet kellonajat palvelimelta kun yhteys saadaan takaisin.
  
  


### Poikkeukset
 
   * P1	Internet yhteys katkeaa ja se ei palaa.
   


	
### Lopputulos	

Asiakas säätää laitteen asetuksia ja yhteys katkeaa. Vartin kuluttua yhteys saadaan takaisin ja asiakas pystyy jatkamaan toimiaan siitä mihin jäi.
	

### Käyttötiheys	

Yhteys katkoksia tulee oletettavasti kerran kahdessa kuukaudessa.	

[Takaisin Vaatimusmäärittelyyn](https://github.com/Haxxori/PetCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely)