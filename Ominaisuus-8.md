# Ominaisuus Lemmikin lisääminen palveluun

* Ominaisuuden vastuuhenkilö: karppa1
* Status (Ehdotus)

### Kuvaus

Käyttäjä voi lisätä uuden lemmikin tiedot palvelun tietokantaan etäyhteyden avulla.

### Käyttötapaukset (Use Cases)

* [[UseCase1.3|UseCase1.3]] 

### Alustavat käyttäjätarinat (User Storys)

* _Käyttäjänä haluan, että yhteydenotto palveluun kestää alle sekunnin._
* _Käyttäjänä haluan, että järjestelmä näyttää minulle vahvistuksen tapahtuman onnistumisesta, kun lisään uuden lemmikin tiedot palveluun._
* _Käyttäjänä haluan, että uuden lemmikin lisäämisen jälkeen järjestelmä näyttää minulle listan kaikista lemmikeistäni, jotka olen lisännyt palveluun._

### Käyttöliittymänäkymä/mock

![](https://openclipart.org/image/300px/svg_to_png/178764/1370010418.png&disposition=attachment)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Yhteys palveluun on avauduttava alle sekunnissa
* Järjestelmä tarkistaa ennen uuden lemmikin tietojen lisäämistä, onko asiakas lisännyt lemmikin tiedot jo aikaisemmin palveluun 
* Uuden lemmikin tietojen lisäämisen jälkeen, järjestelmä hakee tietokannasta asiakkaan kaikkien lemmikkien tiedot ja listaa ne asikkaan nähtäville 

### Ominaisuuteen liittyvät rajaukset

* Yhteyden muodostamisen nopeus riippuu asiakkaan yhteyden nopeudesta

### Testauksessa huomioitavaa:

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa