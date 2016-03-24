### Testitapaus ID  : Testitapaus 2

  * Testitapauksen suunnittelija: K2961
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 24.03.2016

### Päivityshistoria

* 17.03.2016 - K2961 - Lisätty mockup

### Testin kuvaus

Tarkista, ettei ruoan annostelijaluukku jumiudu ja aiheuta eläimelle aliravitsemustilaa.

### Testin tavoite

Tarkistetaan, että ruokinta laite ei aiheuta lemmikkieläimelle kärsimystä ruokintaluukun jumiutumisen takia. Mittaus tehdään käyttäjärajapinnasta.

### Linkit

  * Ominaisuus: [Ominaisuus 2](https://github.com/K2961/Ohjelmistokehitys/wiki/Ominaisuus-2)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, Ruokintaluukun nopeusanturit asennettu, Hidastukamerat asennettu, Kirjautumistunnus luotu, Ohjelma asennettu älypuhelimeen, Luukun ohjelmoitu avaamis - ja sulkemismekanismi asennettu.

### Testiaskeleet (Test Steps)


Toista seuraavat testiaskeleet avaamis -ja sulkemisnopeudella 30%, 50%, 80%, 180% 
 1. Avaa PetCapsule ohjelma ja kirjaudu sisään.
 2. Avaa ja sulje luukku ajassa 0,1 sekuntia/1 000 000 kertaa.
 3. Analysoi hidastuskameran kuvaa sekä nopeusantureita.
 4. Kirjaudu ulos ohjelmasta.
 5. Sammuta ohjelma.

### Huomioitava testin aikana

 * *Huomioi:* Ruokintaluukun tilan tarkkailu. Tuleeko kulumia, hajoaako.

### Testin lopputilanne (End-State)

Luukku ei jumiutunut eikä rikkoontunut testin aikana.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Ruokintalaitteen luukku ei jumiutunut.
FAIL Ruokintalaitteen luukku jumiutui/hajosi useasti.
