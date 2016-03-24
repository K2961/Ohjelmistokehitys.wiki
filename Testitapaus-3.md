### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: karppa1
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 24.3.2016

### Päivityshistoria

* versio 0.1 - 24.3.2016 - karppa1 - testitapaus luotu

### Testin kuvaus

Testaa, että harjaus tapahtuu joko kuivaharjauksena tai märkäharjauksena.

### Testin tavoite

Testataan, että harja toimii ilman vettä ja veden kanssa.

### Linkit

  * Ominaisuus: [Robottiharja](https://github.com/K2961/Ohjelmistokehitys/wiki/Ominaisuus-3)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, kirjautuminen tehty onnistuneesti, harjan käyttö mahdollista, yksikössä pesunestesäiliöt toiminnassa.

### Testiaskeleet (Test Steps)

 1. Käynnistä kuivaharjaus
 2. Sammuta kuivaharjaus
 3. Käynnistä märkäharjaus
 4. Sammuta märkäharjaus

### Huomioitava testin aikana

 * *Huomioi:* Kuivaharjauksen aikana ei saa harjauksen yhteydessä tulla vettä/pesunestettä
 * *Huomioi:* Märkäharjauksen aikana harajauksen yhteydessä on tultava vettä/pesunestettä

### Testin lopputilanne (End-State)

 - Harjan käyttö onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kuivaharjauksen yhteydessä ei tullut vettä/pesunestettä ja märkäharjauksen yhteydessä tuli vettä/pesunestettä

FAIL Kuivaharjauksen yhteydessä tuli vettä/pesunestettä ja märkäharjauksen yhteydessä ei tullut vettä/pesunestettä
