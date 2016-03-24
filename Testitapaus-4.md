### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: VilRan
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 26.06.2015 - VilRan - testitapaus luotu

### Testin kuvaus

Testataan, että puhelu päättyy onnistuneesti.

### Testin tavoite

Tarkistetaan, että käyttäjä pystyy poistumaan puhelu-tilanteesta.

### Linkit

  * Vaatimus: [REQID10202]()   
  * Käyttötapaus: [UC2.3](https://github.com/K2961/Ohjelmistokehitys/wiki/UseCase2.3)
  * Ominaisuus: [Puhelu](https://github.com/K2961/Ohjelmistokehitys/wiki/Ominaisuus-1)

### Alkutilanne (Pre-state): 

Ohjelma on puhelu-tilanteessa.

### Testiaskeleet (Test Steps)

1. Paina "Lopeta puhelu" näppäintä
2. Tarkista, että yhteys on katkennut
3. Tarkista, onko ohjelma palannut takaisin puhelua edeltävään valikkoon


### Huomioitava testin aikana




### Testin lopputilanne (End-State)

Ohjelma on palannut takaisin puhelua edeltävään valikkoon.


### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Yhteys on purettu ja ohjelman käyttöä voidaan jatkaa

FAIL Yhteys ei purkaudu tai ohjelma jää jumiin

