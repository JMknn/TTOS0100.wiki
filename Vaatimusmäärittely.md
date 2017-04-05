# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Opinnäytetöiden läpikäyminen on koulutushenkilökunnalle turhan raskasta, joten meidän pitäs nyt helpottaa heidän elämäänsä.


### Palvelukuvaus

Palvelun tarkoituksena on opinnäytetöiden sähköinen arvionti.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen JAMK

### Vaatimusmäärittelyn toimittaja

Mäkinen Jaakko K8964

## Asiakastarina

Opiskelija Matti Mattirson rupeea työstään työtään. Opiskelija laittaa aikaansaannoksensa palveluun, jolloin koulutusvastaava tutkii mitä on saatu aikaan ja ilmoittellee opiskelijalle jos on jotain virheitä tai hämminkiä.
Opiskelija saa palautteen koulutusvastaavalta ja korjaa jos korjaa. Muutokset tehtyään opiskelija uudelleen palauttaa tekosensa palveluun ja tällä kertaa ope näyttää peukkua. Kun koulutusvastaava1 on hyväksynyt työn, menee se toiselle koulutusvastaavalle. Tältäkin tulee hyväksityksi. Työ kulkee vastaavilla ja vertaisarviojilla. He täyttävät arvionti lomakkeen josta palvelu sitten laskee keskiarvon , jonka koulutusvastaava sitten vielä tarkistaa.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)


## Sidosryhmäkuva (Stakeholder map)
![](http://student.labranet.jamk.fi/~K8964/OhjSuun/sidosryhmat.png)

Profiilikuvaukset
Opiskelija Matti
* -Harjoitustyön tehnyt opiskelija
* -Hänestä olisi kätevä olla joku työkalu jolla voisi hoitaa harjoitustyön arviottamisen.

Ohjaaja 1 Opettavainen Ope
* -Jamkin alaisuudessa oleva ope.
* -Haluaisi helpostusta työhönsä, ehkä jonkinlaisen palvelun jossa hän voisi hoita arvionninsa

Ohjaaja 2 Kouluttavainen Kolli
* -Jamkissa 8-vuotta työnskenelly lehtorin mielestä olisi aika päivittää tapaa jolla he tekevät työntää.
* -Pelaa harratukseksenaan jalkapalloa


Valvoja Verneri Valvi
* -Tällä hetkelle on JAMKissa it-instituutissa opena.
* -Verneri pitää huolen opinnäytetöiden etenimesestä. Hän valvoo prosessia.
* -On vahvasti sitä mieltä että arvionti prosessia pitäisi päivittää.

Vertaisarvioja Veera
* -Veera toimii Matin vertaisarviojana

Hakkeri Harri
* -Harri haluaa estää uuden arvionti palvelu käyttöön oton, ja hän ei kaihda keinoja saavuttaakseen päämääränsä


## Asiakaspolku (Customer Journey)

![](http://student.labranet.jamk.fi/~K8964/OhjSuun/asiakaspolku.png)

## Viestiyhteyskaavio
![](http://student.labranet.jamk.fi/~K8964/OhjSuun/viestintakaavio.png)

##  Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| REQ001 | Toimii muutenkin kun Jamkin sisäisessä verkossa |
| REQ002 | Toimii useilla selaimilla |
| REQ003 | Käytettävissä esim: jos on värisokea | 
| REQ004 | Tarvittaessa monta eri kirjautumis vaihtoehtoa |
| REQ005 | Saatavilla useilla kielillä | 


## Yleiset käyttötapaukset (General Use Cases)
### Keissi 1
Tässä käyttötapauksessa ohjaajaa arvio työn.

### Käyttäjäroolit
* Opiskelija
* Arvioja 

### Ehdot
Opiskelija palauttaa työnsä ensimäistä arviointia varten. Arvioja näkee järjestelmästä työn, jolloin hän arvio sen.
Arvioja antaa palautatte tarpehen mukaan.

### Kuvaus
1.Ohjaaja avaa lomakkeen
2.Ohjaaja tyättää sen ja se lähtee eteenpäin
3.Arvio tallentuu tietokantaan
4.Arviotu saa tiedon arvionnista

### Poikkeukset/ Ongelmat
1.Ohjaaja ei saa lomakketta auki esim: yhteys ongelman takia tai väärän palautusmuodon takia.
2 ja 3 .Ohjaajan arvionti ei tallennu tietokantaa.
4. Opiskelija ei saa tietoa arvionnista

###Lopputulos
Työ on arviotu ja opiskelija on siitä tietonen

### Keissi 2
Opiskelija palauttaa itsearvionninsa.

### Käyttäjäroolit
* Opiskelija
* Arvioja 

### Ehdot
Opiskelija palautettua työ ohjaajallle viimeistä kertaa, suorittaa opiskelija itsearvionnin, joka otetaan mukaa lopulliseen arviontiin.

### Kuvaus
1.Opiskelija suorittaa itsearvionnin järjestelmässä
2.Arvioja arvio järjestelmässä
3.Järjestelmä lisää kummatkin arviot tietokantaa
4.Lopullinen arvosana muodostetaan näiden avulla

### Poikkeukset/ Ongelmat
1.Opiskelija ei pysty suorittamaan itsearviontia
2 ja 3.Opiskelijan itsearvionti ei tallennu tietokantaan.
4.Puuttelisen tietokkannan takia arvosanaa ei tule.

###Lopputulos
Järjestelmä vastaanottaa arvionnit ja lisää ne tietokantaa


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Muokkaus mahdollisuuden omille töilleen, Edit, Remove etc |
| REQ002 | Keskiarvo nähtävillä |
| REQ003 | Feedback kunnossa, palvelu ilmoitta kun lataus, arviointi, muokkaus onnistunut | 
| REQ004 | Opiskelijalle ja arviojalle sähköposti tai puhelinviesti ilmoitus saatavilla | 
| REQ005 | Palvelussa voi käyttää jo olemassa olevia Jamk tunnuksia |
| REQ006 | Ongelmatilanteissa infoa käyttäjälle, virheiloitus etc |
| REQ007 | Linkkien luominen oltava mahdollisa |
| REQ008 | Palvelu säilyttää puoliksi täytetyt arviot, lomakkeet, jotta niitä voi jatkaa myöhemmin |

### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Ruuhkanhallinta |
| REQ002 | Erinäiset selainlaajennukset eivät ole konfliktissa palvulun kanssa|| 
| REQ003 | Nopea ja sulavat käyttäjä kokemus || 

### Luotettavuus?

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | HTTPS | 

### Tietoturva?

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Mobiilivarmenne käytössä ensimäisellä kirjautumisella |
| REQ002 | Pankkitunnus käytössä ensimäisella kirjautumisella |


## Palvelu MockUp-prototyyppi
LINKITÄ KUVAT KUNHAN KOULUSSA PÄÄSEN KÄSIKSI
## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti |
| :-: | :-: |
| Arvionti | | |
| Tallennus | | |
| Palautus | 

## Arvionti

###Kuvaus
 * Arvionti tapahtuu lomakkeella
 * Lomakkella saatavilla arvionti asteikko ja palaute tekstilaatikko.
 * Arvionnin tarpeesta tulee Arviojalle ilmoitus
TÄHÄN KUVA TAAS KOULUS

###Ominaisuuden toiminnaliset vaatimukset
|:-:|:-:|
| REQ001 | Muokkaus mahdollisuuden omille töilleen, Edit, Remove etc |
| REQ002 | Keskiarvo nähtävillä |
| REQ004 | Opiskelijalle ja arviojalle sähköposti tai puhelinviesti ilmoitus saatavilla |
| REQ008 | Palvelu säilyttää puoliksi täytetyt arviot, lomakkeet, jotta niitä voi jatkaa myöhemmin |

###Ominaisuuden  ei-toiminnalliset vaatimukset 
|:-:|:-:|
| REQ002 | Toimii useilla selaimilla |
| REQ003 | Käytettävissä esim: jos on värisokea |
| REQ005 | Saatavilla useilla kielillä | 

###Ominaisuuden testit
|:-:|:-:|
| T2 | Arviominen| Testattavuus | 
| T3 | Ilmoitus | Testattavuus |

##Tallennus

###Kuvaus
* Järjestelmä tallentaa kesken jääneet lomakkeet.
KUVAA TÄHÄN IDI NAHYI JOTVA JUMATSI CYKABLIET
###Ominaisuuden toiminnaliset vaatimukset
|:-:|:-:|
| REQ001 | Muokkaus mahdollisuuden omille töilleen, Edit, Remove etc |
| REQ008 | Palvelu säilyttää puoliksi täytetyt arviot, lomakkeet, jotta niitä voi jatkaa myöhemmin |

###Ominaisuuden  ei-toiminnalliset vaatimukset 
|:-:|:-:| 
| REQ001 | Toimii muutenkin kun Jamkin sisäisessä verkossa |
| REQ002 | Toimii useilla selaimilla |
| REQ003 | Käytettävissä esim: jos on värisokea | 
###Ominaisuuden testit
|:-:|:-:|
| T2 | Arviominen| Testattavuus | 

##Palautus

###Kuvaus
* Oppilas palauttaa työnsä palveluun
* Tämä nopeuttaa arvionti prosessia
###Ominaisuuden toiminnaliset vaatimukset
|:-:|:-:|
| REQ001 | Muokkaus mahdollisuuden omille töilleen, Edit, Remove etc |
| REQ003 | Feedback kunnossa, palvelu ilmoitta kun lataus, arviointi, muokkaus onnistunut | 
| REQ004 | Opiskelijalle ja arviojalle sähköposti tai puhelinviesti ilmoitus saatavilla | 
| REQ005 | Palvelussa voi käyttää jo olemassa olevia Jamk tunnuksia |

###Ominaisuuden  ei-toiminnalliset vaatimukset 
|:-:|:-:| 
| REQ001 | Toimii muutenkin kun Jamkin sisäisessä verkossa |
| REQ002 | Toimii useilla selaimilla |
| REQ003 | Käytettävissä esim: jos on värisokea | 
| REQ005 | Saatavilla useilla kielillä | 

###Ominaisuuden testit
|:-:|:-:|
| T1 | Kirjautuminen | Testattavuus | 
| T3 | Ilmoitus | Testattavuus |

# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| T1 | Kirjautuminen | Testattavuus | 
| T2 | Arviominen| Testattavuus | 
| T3 | Ilmoitus | Testattavuus |




## T1

### Kuvaus

Testaataan pystyvätkä käyttäjät kirjautumaan.

### Tarkoitus
Varmistetaan että kaikki pystyvät kirjautumaan kunnolla, ja että eri arvoiset tunnukset (Esim Ope,Opiskelija tai vierailija tunnukset) eivät saa kirjaututessaan vääriä oikeuksia ja että heillä tulostuu näytölle oikeat tiedot.

### Alkutilanne

Testaajilla on enneltaan tunnukset ja järjestelmä on käynnissä.

### Vaiheet
1.Kirjoitat tunnukset
2.Login
3.Logout
4.Toista tarpeellisen määrän käyttäen eri tunnuksia

###Lopputilanne
Kaikki toimii, testi meni läpi

## T2

### Kuvaus
Testaataan lomakkeiden täyttöä.
### Tarkoitus
Lomakkeidein toiminnan varmistaminen
### Alkutilanne
Testaajalla on lomakkeen täyttötilanteessa valmiina testaamaan sen toimivuus.
### Vaiheet
1.Testaaja arvio opinnäytetyötä.
2.Käyttäjä tallentaa arvionsa.
3.Käyttäjä sulkee lomakkeen täytön.
4.Käyttäjä avaa lomakkeen uudestaan, tarpeellisen määrän eriarvoisilla tunnuksilla

###Lopputilanne
Työtä on pystytty arviomaan useilla eri tunnuksilla, testi meni läpi.

##T3
### Kuvaus
Testataan ilmoitus toiminto.
### Tarkoitus
Varmistetaan toimiiko käyttäjälle tarkoitettu ilmoitus saatavilla olevasta arvionnista tai arviotavasta.
### Alkutilanne
Luodaan upouusi työ arvioitavaksi.
### Vaiheet
1.Arviodaan työ
2.Tarkistetaan onko ilmoitus toiminto tehnyt tehtävänsä ja ilmoittanut arvionnin kohteelle arvionnista.
3.Toistetaan tarpellisen monta kertaa sekä niin että työ arviodaan , että työ latadaan arviotavaksi, ja seurataan ilmoitusten saapumista.
###Lopputilanne
Jos ilmoitukset tulevat opiskelijalle silloin kun työ on arviotu, tai ilmoitus tulee arviojalle silloin kun opiskelija palauttaan sen arviotavaksi, on testi mennyt läpi.
### Dokumentit, standardit ja lähteet

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


