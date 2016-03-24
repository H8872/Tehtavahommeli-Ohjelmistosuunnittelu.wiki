### Testitapaus ID  : TCID0001

  * Testitapauksen suunnittelija: Laine
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 24.3.2016

### Päivityshistoria

* versio 0.1 - 24.3.2016 - Laine - testitapaus luotu

### Testin kuvaus

esim: Tarkista että kirjautumiseen kuluva aika ei ylitä 3 sekunnin rajaa alle palvelun ollessa kuormitettu alle 80 % 

### Testin tavoite

esim: Tarkistetaan, että palvelun kuormitusaste ei vaikuta liiaksi kirjautumiseen käytettävään aikaan. Kirjatuminen testataan palvelun ollessa eri kuormitusasteilla. Mittaus tehdään käyttäjärajapinnasta.

### Linkit

  * Vaatimus: [REQID00001]() Käyttäjän pitää tehdä oma tili, jotta voi käyttää PetCapsulen ominaisuuksia
  * Käyttötapaus: [UCKirjautuu sisään]()
  * Ominaisuus: [Kirjautuminen]()

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, kirjautumistunnus luotu

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet
 1. Anna rekisteröityneen tilin tunnus ja salasana
 2. Kirjaudu sisään
 3. Kirjaudu ulos palvelusta
 4. Anna väärä tilin tunnus ja random salasana
 5. 

### Huomioitava testin aikana

 * *Huomioi:* Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

 - Laillinen kirjaantuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Laillinen kirjautuminen onnistui ja laiton epäonnistui
FAIL Laillinen kirjautuminen onnistui tai laiton onnistui