# Ominaisuus Robottiharja

* Ominaisuuden vastuuhenkilö: K2961
* Status Ehdotus

### Kuvaus

PetCapsule -yksikköön liitettävä robottiharja. Robottiharjan harjausnopeutta ja voimakkuutta voi säätää halutunlaiseksi. Harjauksen yhteyteen voi valita joko kuivapesun tai sitten veden kera pesemisen harjan kera tai ilman.


### Käyttötapaukset (Use Cases)

näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 1](link to use case)
* [Use Case 1](link to use case)


### Alustavat käyttäjätarinat (User Storys)

* _Käyttäjänä haluan, että lemmikkiäni harjataan kevyesti ja monipuolisesti, kun en ole kotona._
* _Käyttäjänä toivon, että kovasti hilseilevää lemmikkiä pestään sopivan lämpimällä vedellä sekä harjataan hoitoshamppoolla._
* _Käyttäjänä haluan, että lemmikkiäni harjataan kovempaa, jotta kaikki irtokarvat lähtisivät, että kalliit mattoni olisivat puhtaampia._

### Käyttöliittymänäkymä/mock

![](https://openclipart.org/image/300px/svg_to_png/178764/1370010418.png&disposition=attachment)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Säädettävä voimakkuus, eläin ei saa kärsiä.
* Kuiva- ja märkäharjaus vaihtoehdot.
* Nopea lemmikin turkin kuivaus.
* Harja tunnistaa onko turkissa irtokarvoja, joita harjata pois.

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Harjauksen pitää alkaa max < 0.5 s käyttäjän painalluksesta.
* Harjauksen voimakkuuden pitää vaihtua reaaliajassa.

### Ominaisuuteen liittyvät rajaukset

* Tervehdysviestin muodon on noudatettava standardia ZZZ123.1


### Testauksessa huomioitavaa:

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa
* Eläimet eivät saa kärsiä.


### Aikataulu/Roadmap






