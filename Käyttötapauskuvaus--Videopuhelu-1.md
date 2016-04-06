## KÄYTTÖTAPAUS Videopuhelun muodostaminen 1

Käyttäjä muodostaa videopuhelun kännykkä appin kautta


###Laatija	Timo hentunen.

  * 2.2.2016 / Versio1
  * Prosessi	Videopuhelun luonti.
  
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	Käyttäjä	Luku- ja kirjoitusoikeudet
  * rooli 2	Lemmikki	
  * rooli 3	Tietokanta	Kaikki oikeudet

### Esitiedot/ehdot	

  * Järjestelmässä on valmiiksi linkitetty kännykkä tietokannan kanssa ja rekisteröinti on myös tehty valmiiksi.	
  * Käyttäjä on kirjautunut järjestelmään omilla tunnuksillaan. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta.

### Käyttötapauksen kuvaus

  * 1	Esim. Käyttäjä avaa kännykkä sovelluksen. Automaattinen kirjautuminen mikä muistaa käyttäjän laitteen.
  * 2	Esim. Järjestelmä tarkistaa että käyttäjä vastaa tietokannassa olevia tietoja
  * 3   Esim. Yhteys luodaan boxin ja kännykän välillä
  * 4   Esim. Kun yhteys katkaistaan se katkeaa kännykän ja palvelimen välillä.
  


### Poikkeukset
 
   * P1	Internet yhteys katkeaa, videopuhelu on muodostettu VOIPin kautta ja se pyrkii saamaan sen mahdollisimman nopeasti takaisin päälle. Tietyn ajan jälkeen jos puhelua ei olla voitu jatkaa se katkaistaan automaattisesti.


	
### Lopputulos	

Asiakas kirjautuu sisään ja tiedot haetaan automaattisesti palvelimelta. Tämän jälkeen asiakas haluaa ottaa videoyhteyden pet capsuleen, soittamiseen ei saa kulua aikaa enempää kuin 30s. Yhteyden muodostuttua videokuva ilmestyy capsulen ja appin/tietokoneen välille.
	

### Käyttötiheys	

Yhteyksiä luodaan oletettavasti kerran päivässä.	

[Takaisin Vaatimusmäärittelyyn](https://github.com/Haxxori/PetCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely)