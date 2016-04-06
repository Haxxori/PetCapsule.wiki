Käyttötapauskuvaus-pohja


## KÄYTTÖTAPAUS Tunnuksien luonti ja Petcapsule-yksikön rekisteröinti

Käyttötapauksen tavoitteena on luoda käyttäjälle tunnukset ja rekisteröidä petcapsule-yksikkö käyttäjälle.

###Laatija Makekin
  * Versio	1.0
  * Prosessi	Petcapsulen käyttöönotto

### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	Käyttäjä
  * rooli 2	Petcapsule-palvelin
  

### Esitiedot/ehdot	

* Asiakas hankkinut uuden Petcapsule-yksikön ja on mennyt yrityksen verkkosivuille suorittamaan rekisteröintiä.
* Paketin mukana on toimitettu käyttämätön rekisteröintikoodi

### Käyttötapauksen kuvaus

  * 1	Käyttäjä kirjaa tietonsa manuaalisesti rekisteröintisivuilla tai käyttää Facebook-tunnuksiaan kirjautumiseen
  * 2	Palvelin tarkistaa, ettei kyseistä käyttäjää ole jo rekisteröity aiemmin järjestelmään
  * 3	Mikäli kaikki menee kuten pitääkin, käyttäjää pyydetään syöttämään aktivointikoodi
  * 4	Koodin syöttämisen jälkeen Petcapsule-yksikkö ja käyttäjätunnus on yhdistetty ja valmiina käyttöön
  

### Poikkeukset
 
* Käyttäjätunnus on jo rekisteröity
* Aktivointitunnus on jo käytetty aiemmin 

	
### Lopputulos	

Asiakkaan tiedot on rekisteröity järjestelmään, käyttäjätunnus on luotu ja Petcapsule-yksikkö on yhdistetty käyttäjätunnuksen. Käyttöoikeus yksikköön on mahdollista jakaa myös muille käyttäjille (perheenjäsenet yms) tarvittaessa

### Käyttötiheys	
Rekisteröinti ja aktivointi tehdään yhdelle Petcapsulelle oletuksena vain kerran käyttöönotto vaiheessa

[Takaisin Vaatimusmäärittelyyn](https://github.com/Haxxori/PetCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely)
