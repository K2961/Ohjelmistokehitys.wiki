### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: karppa1
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 24.3.2016

### Päivityshistoria

* versio 0.1 - 24.3.2016 - karppa1 - testitapaus luotu

### Testin kuvaus

Testaa, että videovalvonnan voi kytkeä päälle ja pois päältä.

### Testin tavoite

Testataan, että videovalvonnan saa kytkettyä päälle ja pois päältä.

### Linkit

  * Ominaisuus: [Videovalvonta](https://github.com/K2961/Ohjelmistokehitys/wiki/Ominaisuus-6)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, kirjautuminen onnistunut, videovalvonnan käyttö mahdollista.

### Testiaskeleet (Test Steps)

 1. Käynnistä videovalvonta
 2. Mittaa aika kauanko kuvayhteyden muodostaminen kesti
 3. Sammuta videovalvonta
 4. Mittaa kuluttaako kamera virtaa ja varaako kamera kaistaa

### Huomioitava testin aikana

 * *Huomioi:* kuvayhteys muodostuu välittömästi (alle 1s)
 * *Huomioi:* sammutettuna kamera ei saa kuluttaa virtaa
 * *Huomioi:* sammutettuna kamera ei saa varata kaistaa

### Testin lopputilanne (End-State)

 - Videovalvonnan kuvayhteys toimii

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kuvayhteyden muodostamiseen kului aikaa < 1 sekuntia, sammutettuna kamera ei kuluta virtaa eikä varaa kaistaa

FAIL Kuvayhteyden muodostamiseen kului aikaa >= 1 sekuntia, sammutettuna kamera kuluttaa virtaa ja/tai varaa kaistaa
