### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: VilRan
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - VilRan - testitapaus luotu

### Testin kuvaus

Tarkistetaan, ettei puhelun muodostumiseen mene 1 sekuntia kauempaa.

### Testin tavoite

Estää kärsimättömän käyttäjän raivostuminen puhelun muodostamisen aikana.

### Linkit

  * Vaatimus: [REQID10202]()   
  * Käyttötapaus: [UC2.1](https://github.com/K2961/Ohjelmistokehitys/wiki/UseCase2.1)
  * Ominaisuus: [Videopuhelu](https://github.com/K2961/Ohjelmistokehitys/wiki/Ominaisuus-1)

### Alkutilanne (Pre-state): 

Käyttäjä on ohjelman puhelinluettelossa.

### Testiaskeleet (Test Steps)

1. Jokaiselle elukalle puhelinluettelossa...
  1.1. Paina elukan nimeä
  1.2. Mittaa puhelun muodostumiseen kuluva aika

### Huomioitava testin aikana

* _Huomioi_: Puhelu muodostuu oikeaan yksikköön.

### Testin lopputilanne (End-State)

Puhelu alkaa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Puhelun muodostumiseen kului =< 1 sekunti

FAIL Puhelun muodostumiseen kului > 1 sekunti
