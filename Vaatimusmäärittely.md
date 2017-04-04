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

""KUVA TÄHÄN KUNHAN PÄÄSEN KOULUN KONEELLE""

## Sidosryhmäkuva (Stakeholder map)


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

"KUVA KUN PÄÄSEN KOULUN KONEELLE"


##  Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


| Id | Vaatimuksen kuvaus | 
|:-:|:-:|:-:|:-:|
| REQ001 | Toimii muutenkin kun Jamkin sisäisessä verkossa |
| REQ002 | Toimii useilla selaimilla |
| REQ003 | Käytettävissä esim: jos on värisokea | 
| REQ004 | Tarvittaessa monta eri kirjautumis vaihtoehtoa |
| REQ005 | Saatavilla useilla kielillä | 


## Yleiset käyttötapaukset (General Use Cases)
!?!?!?!
## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)
| Id | Vaatimuksen kuvaus |
|:-:|:-:|:-:|:-:|
| REQ001 | Muokkaus mahdollisuuden omille töilleen, Edit, Remove etc |
| REQ002 | Keskiarvo nähtävillä |
| REQ003 | Feedback kunnossa, palvelu ilmoitta kun lataus, arviointi, muokkaus onnistunut | 
| REQ004 | Opiskelijalle sähköposti tai puhelinviesti ilmoitus kun työ arviotu | 
| REQ005 | Palvelussa voi käyttää jo olemassa olevia Jamk tunnuksia |
| REQ006 | Ongelmatilanteissa infoa käyttäjälle, virheiloitus etc |
| REQ007 | Linkkien luominen oltava mahdollisa |
| REQ008 | Palvelu säilyttää puoliksi täytetyt arviot, lomakkeet, jotta niitä voi jatkaa myöhemmin |

### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|:-:|:-:|
| REQ001 | Ruuhkanhallinta |
| REQ002 | Erinäiset selainlaajennukset eivät ole konfliktissa palvulun kanssa|| 
| REQ003 | Nopea ja sulavat käyttäjä kokemus || 

### Luotettavuus?

| Id | Vaatimuksen kuvaus |
|:-:|:-:|:-:|:-:|
| REQ001 | HTTPS | 

### Tietoturva?

| Id | Vaatimuksen kuvaus |
|:-:|:-:|:-:|:-:|
| REQ001 | Mobiilivarmenne käytössä ensimäisellä kirjautumisella |
| REQ002 | Pankkitunnus käytössä ensimäisella kirjautumisella |

### Käytettävyys

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi


qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


## Tärkeimmät tunnistetut ominaisuudet (Features)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


