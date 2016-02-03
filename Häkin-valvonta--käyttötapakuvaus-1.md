Käyttötapauskuvaus-pohja

# Lähde

Tämä wiki-dokumentin runko pohjautuu seuraavaan lähteeseen. 

http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173

Kiitokset alkuperäisen tekijöille!


## KÄYTTÖTAPAUS HÄKIN VALVONTA 1

Käyttötapauksen tavoitteena on tutkia häkin valvontaa hieman eri tilanteissa. Ensimmäinen käyttötapakuvaus perustuu sensoreilta saapuvan datan perusteella muodostettavaan videoyhteyteen omistajalle. 



###Laatija	Markus Hänninen

  * 03.02.2016. Versio 1.0
  * Prosessi on osa häkin valvontajärjetelmän käyttöä
  
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	Lemmikki petcapsulessa
  * rooli 2	Petcapsulen oma palvelin
  * rooli 3	Petcapsulen ja lemmikin omistaja

### Esitiedot/ehdot	

  * Petcapsule järjestelmään on sisäänrakennettuna erilaisia sensoreita, mikrofoni ja kamera. Petcapsule on yhteydessä yrityksen palvelimiin ja näihin palvelimiin asiakas ottaa tarvittaessa yhteyttä. 	
  * Petcapsuleen on mahdollista ottaa käyttöön default asetukset tai määrittää advanced settingseissä tietyt parametrit, joilla petcapsule ottaa yhteyttä asiakkaan matkapuhelimeen (joko appsin kautta tai tekstiviestillä riippuen asiakkaan määrittämistä asetuksista) 
### Käyttötapauksen kuvaus

  * 1	Lämpötila-anturi huomaa lämpötilan laskevan annettujen parametrien alle, samalla eläin alkaa pitämään meteliä
  * 2	Petcapsulen palvelimelta lähtee viesti asiakkaan matkapuhelimeen. "Petcapsulen lämpötila on laskenut xx asteeseen, haluatko avata videoyhteyden?"
  * 3	Asiakas avaa videoyhteyden matkapuhelimellaan ja tarkistaa tilanteen
  * 4	Mikäli jotain ongelmaa on havaittavissa, asiakas voi joko säätää lisälaitteita tai kutsua paikalle Petcapsule hoitajan

### Poikkeukset
 
   * P1	
Sensoreiden kalibrointi on virheellinen ja vaikka olosuhteet muuttuvat, sensorit eivät havaitse sitä. Eläin kärsii.

   * P2	
Puhelin on asetettu pois päältä tai verkko on huono, eikä yhteyttä voida muodostaa. Eläin kärsii itsekseen.

   * P3
Kaikki toimii täydellisesti, mutta hoitaja on jurrissa, eikä pysty toimimaan. Eläin kärsii.

   * P4 
Laitteisto on mennyt oikosulkuun ja sulaketauluun säästösyistä asennettu naula polttaa koko talon.
	
### Lopputulos	

Mikäli kaikki menee suunnitelmien mukaisesti, eläin on turvallisessa ja lämpöisessä ympäristössä hyvinvoivana.

### Käyttötiheys	
Laitteisto tarkistaa esimerkiksi kerran pari minuutissa. Mikrofoni voi tarkkailla lemmikkiä tarvittaessa jatkuvasti
