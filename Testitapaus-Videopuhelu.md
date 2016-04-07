- VaatimusID0005: Käyttäjä voi käyttää kirjautumiseen tietokonetta tai älypuhelinta
> Ominaisuus: Kirjaudu sisään appsin tai verkkosivun kautta

- VaatimusID0006: Käyttäjällä voi olla monta lemmikkiä samalla käyttäjätilillä
> Ominaisuus: Valitsee listalta haluamansa "kohteen"

- VaatimusID0007: Käyttäjän kyettävä soittamaan videopuhelu
> Ominaisuus: Aloittaa puhelun painikkeesta

- VaatimusID0008: Käyttäjän kyettävä lopettamaan videopuhelu
> Ominaisuus: Lopettaa puhelun painikkeesta

- VaatimusID0009: Käyttäjä voi kirjautua ulos jo kirjautuneella tilillä
 > Ominaisuus: Kirjaudu ulos


### Testitapaus ID  : TCID0002

  * Testitapauksen suunnittelija: Karhunen
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 31.3.2016

### Päivityshistoria

* versio 0.1 - 31.3.2016 - Karhunen - testitapaus luotu

### Testin kuvaus

Tarkista että videopuhelun soittaminen toimii oikein

### Testin tavoite

Tarkistetaan, että palvelussa soittaminen toimii oikein, antamalla rekisteröidyn tilin tiedot ja rekisteröimättömät tiedot

### Linkit

  * Vaatimus: [REQID00001](https://github.com/H8872/Tehtavahommeli-Ohjelmistosuunnittelu/wiki/Vaatimukset#laine) Käyttäjän pitää tehdä oma tili, jotta voi käyttää PetCapsulen ominaisuuksia
  * Käyttötapaus: [UCVideopuhelu](https://github.com/H8872/Tehtavahommeli-Ohjelmistosuunnittelu/wiki/Use-Case---Videopuhelu)
  * Ominaisuus: [Videopuhelu](https://github.com/H8872/Tehtavahommeli-Ohjelmistosuunnittelu/wiki/Use-Case---Videopuhelu)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, kirjautumistunnus luotu

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet
 1. Anna rekisteröityneen tilin tunnus ja salasana
 2. Kirjaudu sisään
 3. Kirjaudu ulos palvelusta ja kirjautuu uudelleen sisään
 4. Mene kohtaan videopuhelu
 5. Aloita puhelu/lopeta puhelu, testataan toimiiko oikein. 

### Huomioitava testin aikana

 * *Huomioi:* Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* Puhelu alkaa normaalisti
 * *Huomioi:* Äänet kuuluvat, kuva näkyy, asetuksia voi muuttaa.
 * *Huomioi:* Puhelu toimii normaalisti
 * *Huomioi:* Puhelun päättäminen onnistuu 


### Testin lopputilanne (End-State)

 - Videopuhelun pystyy suorittamaan onnistuneesti. 

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Videopuhelun soittaminen onnistui
FAIL Videopuhelun soittaminen epäonnistui