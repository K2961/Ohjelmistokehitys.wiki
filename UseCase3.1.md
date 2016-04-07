## Lisälaitteen ohjaus: Tunnistaminen

Käyttäjä pääsee käyttämään lisälaitteita rekisteröinti ja henkilötietojen varmistuksen jälkeen. Tietokoneella tai älypuhelimen avulla.

## Kuva

![](https://raw.githubusercontent.com/K2961/Ohjelmistokehitys/master/Lis%C3%A4laitteen%20hallinta%20UseCase.png)

![](https://raw.githubusercontent.com/K2961/Ohjelmistokehitys/master/Lis%C3%A4laitteen%20tunnistaminen%20UML%20sequence.png)


###Laatija: K2961.

  * 11.2.2016 / 0.2.
  * Pet Capsule-yksikön käyttöönotto.
	
### Käyttäjäroolit

  * Persoona 1 käyttäjä

### Esitiedot/ehdot	

  * Käyttäjä on tehnyt käyttäjätunnukset palveluun ja rekisteröinyt Pet Capsulen sekä sen sisältämät lisälaitteet.
  * Pet Capsule-yksikkö on valmiudessa ja kaikki asetukset ovat normaali tilassa. 
### Käyttötapauksen kuvaus

  * 1	Käyttäjä lataa ohjelman tietokoneelle tai älypuhelimelle.
  * 2	Käyttäjä kirjautuu sisään ohjelmaan omilla tunnuksillaan.
  * 3	Ohjelma yhdistää palvelimelle, joka tarkistaa ja vertailee käyttäjän henkilö- ja rekisteröintitiedot.
  * 4	Tietojen ollessa oikeat käyttäjälle annetaan käyttöoikeudet Pet Capsulen ohjauskeskukseen. (P1)
  * 5	Käyttäjä voi käyttää lisälaitteita reaaliajassa.

### Poikkeukset
 
   * P1	Palvelin ilmoittaa käyttäjälle, että Käyttäjätunnuksen sisältämät tiedot eivät täsmää. Pyydetään ottamaan yhteyttä tukeen/ tarkistamaan Käyttäjätunnuksen oikeinkirjoitus sekä salasana. Palvelin numeroi ja tallentaa epäonnistuneen kirjautumisen myöhempää vianmääritystä varten.
	
### Lopputulos	

Asiakkaan tuotteet on tunnistettu. Tiedot täsmäävät tietokannassa. Asiakkaalle on lähetetty sähköpostilla vahvistus tuotteen rekisteröinnistä.
Muut vaatimukset 
v1 Kirjautumisen ja tietojen tarkistuksen tulee kestää max. 20sek.

### Käyttötiheys

Tunnistetiedot tarkistetaan kerran viikossa mahdollisten väärinkäytösten tunnistamiseksi.
