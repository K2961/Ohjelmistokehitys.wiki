### Testitapaus ID  : Testitapaus 5

  * Testitapauksen suunnittelija: K2961
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 24.03.2016

### Testin kuvaus

Testataan radio lisälaitteen käyttöä PetCapsule ohjelmassa:
Käyttäjä näkee sillä hetkellä kuuluvan radiokanavan taajuuden.
Käyttäjä saa ilmoituksen, mikäli kanava ei kuulu kunnolla.
Käyttäjä voi etsiä radiokanavia.
Käyttäjä voi tallentaa radiokanavia laitteen muistiin.


### Testin tavoite


Tarkistetaan, että käyttäjä näkee sillä hetkellä kuuluvan radiokanavan taajuuden ja käyttäjä saa ilmoituksen, mikäli kanava ei kuulu kunnolla. Tarkistetaan, että käyttäjän radiokanavien etsintä onnistuu ja käyttäjä voi tallentaa radiokanavia laitteen muistiin.


### Linkit

  * Ominaisuus: [Ominaisuus 5](https://github.com/K2961/Ohjelmistokehitys/wiki/Ominaisuus-5)

### Alkutilanne (Pre-state): 

Palvelu saatavissa, Ohjelma asennettu älypuhelimeen, Kirjauduttu testitunnuksilla ohjelmaan.

### Testiaskeleet (Test Steps)

Toistetaan 3 päivän ajan 10 hengen testiryhmällä.

 1. Avataan radio lisälaitteen asetusikkuna
 2. Katsotaan näkyykö taajuus selkeästi käyttäjälle.
 3. Ilmoittaako laite, jos kuuluvuudessa on häiriötä.
 4. Voiko käyttäjä etsiä radiokanavia.
 5. Voiko käyttäjä tallentaa radiokanavia laitteen muistiin
 6. Kirjaudutaan ulos ja sammutetaan ohjelma.


### Huomioitava testin aikana


 * *Huomioi:* Kuuluvuuden ollessa huono laite ilmoittaa siitä käyttäjälle.
 * *Huomioi:* Radiokanava on sama kuin käyttäjän aiemin valitsema ennen laitteen sammuttamista.

### Testin lopputilanne (End-State)

Kaikki toiminnot toimivat.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kaikki toimi hyvin.
FAIL Muutama toiminto ei toimi/ ei toimi mikään.
