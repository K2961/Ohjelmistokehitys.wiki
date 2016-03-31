## PetCapsule-palvelun/ohjelmiston vaatimusmäärittely
Dokumentin versionumero 0.2

### Materiaalin luokittelu
Julkinen

### Oikeudet
Oikeudet omistaa PetCapsule OY

## Sisältö
* [Johdatus](#johdatus)
* [Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat](#palvelunohjelmiston-tunnistetut-sidosryhmät-ja-asiakkaat)
* [Sidosryhmät](#sidosryhmät)
* [Palvelun osa-aluejako](#palvelun-osa-aluejako)
* [Tärkeimmät asiakaspolut](#tärkeimmät-asiakaspolut)
* [Tärkeimmät piirteet/ominaisuudet](#tärkeimmät-piirteetominaisuudet)
* [Käyttötapaukset](#käyttötapaukset)
* [Testitapaukset](#testitapaukset)
* [Lähteet](#lähteet)

## Johdatus
Tämä dokumentti on tuotettu PetCapsule-projektia varten, joka on osa JAMKin Ohjelmistosuunnittelu- ja testaus kurssin suoritusta.

### Palvelukuvaus
PetCapsule-palvelu mahdollistaa erillisen PetCapsule-yksikön etäkäytön ja -hallinnan.

### Tilaaja
narsuman/PetCapsule OY

### Toimittaja
Ryhmä K4
* [K2961](https://github.com/K2961)
* [karppa1](https://github.com/karppa1)
* [VilRan](https://github.com/VilRan)

### Aikataulu

## Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat

* Yrittäjä A, Franchising-yrittäjä
* Yrittäjä B, Franchising-yrittäjä(hoitokoti)
* Viranomainen A, OKM, ELY-keskus, KS-Liitto, Valvira
* Hakkeri, kiusantekijä 

## Sidosryhmät
* [Sidosryhmäkartta (Stakeholder map)](https://www.lucidchart.com/publicSegments/view/eb3f56dc-54a8-4eeb-8d76-559cacad512e/image.png)

### Asiakasprofiilit
* Asiakas 1, Jarno Purnu, projektimyyjä, Muurame 
* Asiakas 2, Olga Tammimäki, opiskelija, Petäjävesi (Yrittäjä A)
* Asiakas 3, Simo Selin, erityisasiantuntija, asuinpaikka tuntematon (Viranomainen)
* Asiakas 4, Matias Moilanen, Duunari, asuinpaikka tuntematon 
* Asiakas 5, Maija Laatikka, tilapalveluasiantuntija, Jyväskylä (Yrittäjä B)
* Asiakas 6, Eliisa Avanto, eläkeläinen, asuinpaikka tuntematon 
* Asiakas 7, Mauri "Sad Frog" L****n, opiskelija, asuinpaikka tuntematon (Hakkeri)

[Asikasprofiilien esittely](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/esimerkki-asiakasprofiilit.md)

## Palvelun osa-aluejako

Käyttöliittymäversiot:

* Työpöytäversio
* Mobiiliversio
* Kenttäversio

Ohjelmiston osa-alueita:

* Hallintapaneeli
* Tietokanta-palvelut
* Käyttöliittymät
* Autentikointi
* Laskutus


## Tärkeimmät asiakaspolut
* [Pet Capsule-häkin käyttöönotto kotona (Mitä askeleita tarvitaan häkin käyttöönottoon kotona)](https://www.lucidchart.com/publicSegments/view/5f57669a-6004-4d08-9c6c-4018d24cc841/image.png)
* [Pet Capsule-videopuhelu (Puhelun muodostaminen, puhelu ja purku)](https://www.lucidchart.com/publicSegments/view/ab346f74-2197-4f85-94ff-24d42cbac8f0/image.png)
* [Pet Capsule-lisälaitteen ohjaus (Miten tapahtuu lisälaitteen ohjaus)](https://www.lucidchart.com/publicSegments/view/20e9a02c-8803-406f-aac1-0741e1e28170/image.png)


## Tärkeimmät piirteet/ominaisuudet
* [[Ominaisuus 1 - Videopuhelu|Ominaisuus 1]]
* [[Ominaisuus 2 - Ruokinta|Ominaisuus 2]]
* [[Ominaisuus 3 - Robottiharja (pesupalvelu)|Ominaisuus 3]]
* [[Ominaisuus 4 - Ilmastointi|Ominaisuus 4]]
* [[Ominaisuus 5 - Radio|Ominaisuus 5]]
* [[Ominaisuus 6 - Videovalvonta|Ominaisuus 6]]
* [[Ominaisuus 7 - Aromaterapia (hajusteet)|Ominaisuus 7]]
* [[Ominaisuus 8 - Lemmikin lisääminen palveluun|Ominaisuus 8]]
* [[Ominaisuus 9 - Leikittäjä|Ominaisuus 9]]


## Käyttötapaukset
* [[Käyttötapaus 1.1 - Verkon tietojen syöttö|UseCase1.1]]
* [[Käyttötapaus 1.2 - Testauksen käynnistys|UseCase1.2]]
* [[Käyttötapaus 1.3 - Lemmikin lisääminen|UseCase1.3]]
* [[Käyttötapaus 2.1 - Puhelun muodostaminen|UseCase2.1]]
* [[Käyttötapaus 2.2 - Puhelu|UseCase2.2]]
* [[Käyttötapaus 2.3 - Puhelun purkaminen|UseCase2.3]]
* [[Käyttötapaus 3.1 - Lisälaitteen tunnistaminen|UseCase3.1]]
* [[Käyttötapaus 3.2 - Lisälaite yhteyden muodostus|UseCase3.2]]
* [[Käyttötapaus 3.3 - Lisälaitteen käyttäminen|UseCase3.3]]


## Testitapaukset
* [[Testitapaus 1|Testitapaus 1]]
* [[Testitapaus 2|Testitapaus 2]]
* [[Testitapaus 3|Testitapaus 3]]
* [[Testitapaus 4|Testitapaus 4]]
* [[Testitapaus 5|Testitapaus 5]]
* [[Testitapaus 6|Testitapaus 6]]


# Lähteet
* https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/wiki