## KÄYTTÖTAPAUS: Verkon tietojen syöttö 

Käyttäjä antaa langattoman verkon tiedot järjestelmälle palveluun yhdistämistä varten. 

![](https://www.lucidchart.com/publicSegments/view/5c3c4b6c-2a40-4ca7-bf76-e5aaf48f429a/image.png)
![](https://www.lucidchart.com/publicSegments/view/e10c827b-529a-481a-a3cc-e69b804b6391/image.png)

###Laatija: karppa1.

  * 4.2.2016 / versio 1.0.
  * PetCapsule-yksikön käyttöönotto.
	
### Käyttäjäroolit	

  * Persoona 1:	Käyttäjä 

### Esitiedot/ehdot	

  * Käyttäjä on käynnistänyt järjestelmän ja järjestelmä yrittää muodostaa yhteyttä verkkopalveluun. Yhteyden muodostamista varten järjestelmä tarvitsee käyttäjältä langattoman verkon tiedot, jotta yhteys internetiin voidaan muodostaa. 

### Käyttötapauksen kuvaus

  * 1	Käyttäjä syöttää langattoman verkon tunnukset ja salasanan järjestelmään. 
  * 2	Järjestelmä yhdistyy käyttäjän langattomaan verkkoon. (P1) 
  * 3	Järjestelmä ottaa yhteyden verkkopalveluun. (P2)
  * 4	Järjestelmä vastaanottaa tiedon yhteyden muodostumisen onnistumisesta ja ilmoittaa siitä käyttäjälle.

### Poikkeukset
 
   * P1	
Järjestelmä ilmoittaa käyttäjälle, jos yhteyttä verkkoon ei voida muodostaa. Järjestelmä näyttää syötetyt langattoman verkon tiedot ja pyytää käyttäjää tarkistamaan tietojen oikeellisuus ja syöttämään ne uudestaan.

  * P2	
Järjestelmä ilmoittaa käyttäjälle, jos yhteyttä verkkopalveluun ei voida muodostaa. Järjestelmä pyytää käyttäjää yrittämään hetken kuluttua uudelleen.
	
### Lopputulos	

PetCapsule-yksikön verkkoyhteys on muodostettu verkkopalveluun.

### Käyttötiheys	

Verkkoyhteys on muodostettava aina, kun PetCapsule-yksikkö liitetään uuteen langattomaan verkkoon.

### Muuta	