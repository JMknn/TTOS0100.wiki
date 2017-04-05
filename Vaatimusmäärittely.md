# Vaatimusmäärittely


## Sisällysluettelo

* [Johdatus](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#johdatus)
* [Asiakastarina](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#k%C3%A4ytt%C3%B6tapaukset)
* [Yleiset toiminnalliset vaatimukset](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testaus ja laadunvarmistus](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#testattavuus)
* [Lähteet](https://github.com/JMknn/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#dokumentit-standardit-ja-l%C3%A4hteet)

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



## Sidosryhmäkuva (Stakeholder map)
![](https://github.com/JMknn/TTOS0100/blob/master/Images/sidosryhmat.png?raw=true)

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
[Profiili 1](https://github.com/JMknn/TTOS0100/wiki/Profiili-1)

[Profiili 2](https://github.com/JMknn/TTOS0100/wiki/Profiili-2)

[Profiili 3](https://github.com/JMknn/TTOS0100/wiki/Profiili-3)

[Profiili 4](https://github.com/JMknn/TTOS0100/wiki/Profiili-4)

[Profiili 5](https://github.com/JMknn/TTOS0100/wiki/Profiili-5)

[Profiili 6](https://github.com/JMknn/TTOS0100/wiki/Profiili-6)


## Asiakaspolku (Customer Journey)

![](https://github.com/JMknn/TTOS0100/blob/master/Images/asiakaspolku.png?raw=true)

## Touchpoint
![](https://github.com/JMknn/TTOS0100/blob/master/Images/viestintakaavio.png?raw=true)

## Käyttötapaukset

[Käyttötapaus 1](https://github.com/JMknn/TTOS0100/wiki/K%C3%A4ytt%C3%B6tapaus-1-Arvionti)

[Käyttötapaus 2](https://github.com/JMknn/TTOS0100/wiki/K%C3%A4ytt%C3%B6tapaus-2-Itsearvionti)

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
| REQ009 | Opiskelija pitää voida muutta vertaisarviojan tietoja |
| REQ010 | Palvelu ei saa hyväksyä vääriä tiedosto muotoja |

##  Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| REQ001 | Toimii muutenkin kun Jamkin sisäisessä verkossa |
| REQ002 | Toimii useilla selaimilla |
| REQ003 | Käytettävissä esim: jos on värisokea | 
| REQ004 | Tarvittaessa monta eri kirjautumis vaihtoehtoa |
| REQ005 | Saatavilla useilla kielillä | 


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
[Mockup](https://github.com/JMknn/TTOS0100/wiki/Mockup)

## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti |
| :-: | :-: |
| [Arvionti](https://github.com/JMknn/TTOS0100/wiki/Ominaisuus---Arvionti) |Tärkeä|
| [Palautus](https://github.com/JMknn/TTOS0100/wiki/Ominaisuus---Palautus) |Keskitärkeä|
| [Tallennus](https://github.com/JMknn/TTOS0100/wiki/Ominaisuus---Tallennus) |Tärkeä| 






### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| [T1](https://github.com/JMknn/TTOS0100/wiki/Testitapaus-1) | Kirjautuminen | Testattavuus | 
| [T2](https://github.com/JMknn/TTOS0100/wiki/Testitapaus-2) | Arviominen| Testattavuus | 
| [T3](https://github.com/JMknn/TTOS0100/wiki/Testitapaus-3) | Ilmoitus | Testattavuus |
| [T4](https://github.com/JMknn/TTOS0100/wiki/Testitapaus-4) | Poisto | Testattavuus |
| [T5](https://github.com/JMknn/TTOS0100/wiki/Testitapaus-5) | Ruuhkanhallinta | Testattavuus |

### Dokumentit, standardit ja lähteet

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely|



