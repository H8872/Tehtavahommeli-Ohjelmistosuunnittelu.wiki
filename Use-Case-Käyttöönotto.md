##Käyttöönotto

![](https://www.lucidchart.com/publicSegments/view/687d3aca-da8d-4c0a-b7d0-9fc1a608f3b9/image.jpeg)

##Rekisteröi tilin

Yleiskuvaus kun Käyttäjä rekisteröityy palveluun

Laatija Laine

    Päiväys 11.2.-16
    Prosessi Käyttöönotto

Käyttäjäroolit

    rooli 1 Käyttäjä

Esitiedot/Ehdot

    1. Käyttäjä on ostanut PetCapsulen ja tuonut sen kotiin.
    2. Käyttäjällä on käytössään tietokone/älypuhelin.

Käyttötapauksen kuvaus

    0. Käyttäjä katsoo laatikkoa ja näkee ohjeen ladata ohjelman Petcapsulen nettisivuilta tai QR-koodilla puhelimeen
    1.a Käyttäjä lataa puhelimeensa PetCapsule apin
    1.b Käyttäjä lataa tietokoneelle PetCapsule ohjelman
    2. Käyttäjä käynnistää ohjelman/apin
    3. Käyttäjää pyydetään rekisteröimään uusi tili
    4. Käyttäjä antaa tietonsa
    5. Käyttäjä antaa lemmikin/lemmikkien tiedot
    6. Ohjelma kirjaa Käyttäjän automaattisesti sisään ja on valmis käyttämään PetCapsule ohjelmaa

Poikkeukset

    "3."A: Käyttäjällä on jo PetCapsule tili 
     > "Rekisteröidy"-painikkeen alla "Minulla on jo tili"-painike, josta Käyttäjä voi kirjautua sisään vanhoilla tunnuksilla
     > Ohjelma kysyy haluaako tuoda vanhoja lemmikkejä ohjelman tietoihin ja/tai lisätä uusia lemmikkejä
     > Siirry kohtaa 6.
    "3."B: Ei internet yhteyttä
     > Ohjelma kertoo että internet yhteys pakollinen, eikä anna rekisteröidä
     > Jos jo kerran kirjauduttu sisään, voi päästää sisään ja näyttää ja muuttaa käyttäjän/lemmikin tietoja(päivittää seuraavalla kun yhteys muodostetaan)

Lopputulos

    Käyttäjällä on tili PetCapsule pilvipalvelussa

##Kirjautuu sisään

Yleiskuvaus kun Käyttäjä kirjautuu palveluun sisään

Laatija Laine

    Päiväys 25.2.-16
    Prosessi Käyttöönotto

Käyttäjäroolit

    rooli 1 Käyttäjä

Esitiedot/Ehdot

    1. Käyttäjä on rekisteröitynyt palveluun
    2. Käyttäjällä on käytössään tietokone/älypuhelin.

Käyttötapauksen kuvaus

    0. Käyttäjä käynnistää ohjelman/apin
    1. Ohjelma kysyy onko aikaisempaa tiliä
    2. Käyttäjä valitsee 'on' ja antaa tilin sähköpostin ja salasanan
    

Poikkeukset

    "0.": Käyttäjällä ei ole PetCapsule ohjelmaa > Käyttäjä asentaa ohjelman koneelle/puhelimelle
    "2."a: Käyttäjä antaa väärän salasanan / unohtanut salasanan > Paina 'Unohtuiko salasana'-nappia ja anna tiliin sidottu sähköposti osoite
    "2."b: Annettua sähköpostia ei ole sidottu mihinkään tiliin > Ohjelma ilmoittaa käyttäjälle, ja pyytää tarkastaamaan sähköpostin

Lopputulos

    Käyttäjä on kirjautunut sisään palveluun

##Muuttaa tietoja

Yleiskuvaus kun Käyttäjä lisää/muuttaa tietoja 

Laatija Laine

    Päiväys 25.2.-16
    Prosessi Käyttöönotto

Käyttäjäroolit

    rooli 1 Käyttäjä

Esitiedot/Ehdot

    1. Käyttäjä on rekisteröitynyt palveluun
    2. Käyttäjällä on käytössään tietokone/älypuhelin.
    3. Käyttäjä on asentanut PetCapsule ohjelman ja kirjautunut sisään

Käyttötapauksen kuvaus

    1. Käyttäjä haluaa muuttaa lemmikin tai omia tietojaan
    2. Käyttäjä menee omaan profiiliinsa ja painaa "Muuta tietoja"-nappia
    3. Käyttäjä muuttaa tietoja
    4. Käyttäjä painaa "Tallenna"-nappia ja käyttäjää pyydetään todistamaan itsensä esim. turvakysymyksellä
    5. Käyttäjän tiedot tallennetaan ja Käyttäjä siirretään automaattisesti omaan profiiliinsa

Poikkeukset

    "4.": Käyttäjä ei pysty todistamaan itesään
     - Tietoja ei tallenneta, ja pyydetään ottamaan yhteyttä tukeen jos ongelma jatkuu

Lopputulos

    Käyttäjä on kirjautunut sisään palveluun