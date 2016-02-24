## Lisälaitteen ohjaus: Yhdistäminen laitteeseen

 * Käyttäjä avaa tietokoneelle tai älypuhelimelle asennetun ohjelman ja kirjautuu siihen sisään.
 * Laite yhdistää automaattisesti rekisteröityihin laitteisiin, joihin käyttäjätunnuksilla on oikeus. 


## Kuva

![](https://www.lucidchart.com/publicSegments/view/f13c6fe9-9c8d-4d77-9a64-8d12fddde5a6/image.png)

###Laatija	K2961

  * 11.2.2016 / 0.2.
  * Pet Capsule-yksikön käyttöönotto.
	
### Käyttäjäroolit

  * Persoona 1 käyttäjä

### Esitiedot/ehdot	

 
  * PetCapsule on koottu ja toimintavalmiudessa.
  * Käyttäjä on tehnyt käyttäjätunnukset PetCapsulen verkkosivuilla.
  * Käyttäjä on rekisteröinyt PetCapsulen sekä lisälaitteet.
  * Käyttäjä on ladannut PetCapsuleohjelman älypuhelimeen tai tietokoneelle.

### Käyttötapauksen kuvaus

  * 1	Käyttäjä avaa ohjelman.
  * 2	Ohjelma tarkistaa käyttäjätunnuksen aitouden ja käyttöoikeudet sekä rekisteröintitiedot.
(P1)
  * 3	Ohjelma yhdistää automaattisesti viimeksi rekisteröityyn PetCapsule lisälaitteeseen.
(P2)
 * 4 Käyttäjän lopettaessa varmistetaan ohjelman lopetus käyttäjältä ja kirjataan käyttäjä ulos.
(P3)
 * 5 Ohjelma sammutetaan.

### Poikkeukset
 
   * P1	Käyttäjätunnuksen todentamisen epäonnistuessa ilmoitetaan käyttäjää ottamaan yhteys tukeen, sekä kirjataan tietokantaan virheraportti myöhempää vianmääritystä varten.

   * P2 Ohjelma ei yhdistä automaattisesti viimeisimpään lisälaitteeseen. Ohjelma kehottaa ottamaan yhteyttä tukeen tai neuvoo miten yhdistää manuaalisesti.
  
   * P3 Jos ohjelma ei vastaa tai sulkeudu neuvotaan käyttämään Ctrl + Alt + Delete Näppäinyhdistelmää tietokoneella ja Älypuhelimen akku neuvotaan irroittamaan.
	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset 
* v1 Ohjelman pitää toimia kaikilla käyttöjärjestelmillä niin älypuhelimessa kuin tietokoneella.
* v2 Ohjelman täytyy vastata max. 5 sek käyttäjän näppäimen painamisesta.

### Käyttötiheys

Ohjelman toimintoja suoritetaan n.0 - 20000/päivässä
