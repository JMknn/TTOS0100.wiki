## T5
### Kuvaus
Testaan palvelun ruuhkanhallintaa
### Tarkoitus
Selvittää kestää palvelu suurestä käyttäjä määrästä johtuvan kuormituksen.

### Alkutilanne
Palvelu on standardissa käyttökuormituksessa, testaajat valmiina kuormittamaan palvelua.
### Testiaskeleet

1.Palvelu päälle

2.Testaajat aloittavat kuormituksen

3.Useat käyttäjät käyttävät ja kirjautuvat palveluun.

4.Monitoroikaan palvelun toiminta kykyä kuormituksen alaisena

### Lopputilanne
Palvelu kestää kuormituksen
### Testin "tuomio"/tulos (Pass/Fail Criteria):
Jos palvelu toimi ongelmitta kuormituksen aikana tai jos ruuhkanhallinta alkoi rajoittaa käyttöä, toimii palvelu kuten pitääkin ja testi oli läpi