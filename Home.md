# Testaa, luo ja paranna
"Hyvin suunniteltu on puoliksi tehty". Näin sanotaan, mutta joskus on tehokkaampaa vain tehdä puolivalmista koodia, testata ja parannella sitä ajan kuluessa. Test Driven Development on ajattelutapa, jossa ensin kirjoitetaan tai ajatellaan testiä. Sen läpäisemiseksi kirjoitetaan minimimäärä koodia. Sen jälkeen koodia parannetaan ja ajetaan testit uudelleen. Jos virheitä tulee, kirjoitetaan lisää koodia virheiden estämiseksi tai niiden vaikutusten poistamiseksi. 

![TDD-ajattelun malli](https://github.com/Raision-seudun-koulutuskuntayhtyma/Painonhallinta/blob/main/docs/Pictures/TDDkaavio.png)

Perinteisemmässä ohjelmointiajattelussa ja arkkitehtuurin suunnittelussa mietitään ensin karkealla tasolla ohjelman logiikkaa ja algoritmeja. Vuokaaviot ovat eräs väline ohjelman toiminnan hahmottelemiseen.

# Vuokaavioita
## Sanity.py
### Liukuluvun tarkistus
Seuraavassa kuvassa on hahmoteltu vuokaavio, jonka avulla halutaan varmistaa, että syötteenä annettu merkkijono on muunnettavissa liukuluvuksi. Ensimmäisessä vaiheessa piirretään toiminnot ja rakenteet. Kuvassa näkyvät syötteen käsittelyssä tarvittavat toiminnot ja ehdot.

![Vuokaavio ilman koodia](https://github.com/Raision-seudun-koulutuskuntayhtyma/Painonhallinta/blob/main/docs/Drawings/SanityVuokaavio1.png)

Vuokaaviota voi täydentää tarvittavilla muuttujilla ja funktioilla. Täydennyksen jälkeen kaaviota voidaan lähteä muuttamaan ohjelmakoodiksi.

![Vuokaavio ja siihen liittyvää koodia](https://github.com/Raision-seudun-koulutuskuntayhtyma/Painonhallinta/blob/main/docs/Drawings/SanityVuokaavio2.png)

Muuttujien arvoja ohjelman erivaiheissa voi seurata ns. kynätestin avulla. Seuraavassa kuvassa on yhdistetty vuokaavio ja muuttujien asetuskomennot sekä piirretty vanhalla kosmoskynällä muuttujien "reitti" syötteestä lopullisen arvon muodostamiseen.

![Muuttujien arvojen seurantaa ](https://github.com/Raision-seudun-koulutuskuntayhtyma/Painonhallinta/blob/main/docs/Drawings/Kyn%C3%A4testi1.png)

Kuvissa on pyritty käyttämään samaa `syote`-muuttujaa, jonka arvoa on muutettu funktion eri vaiheissa. Jokaisella välivaiheella olisi voinut olla eri niminen muuttuja. Joskus tämä helpottaa ohjelman toiminnan hahmottamista, joskus taas monet muuttujanimet hankaloittavat toiminnan hahmottamista. Pythonin muistinhallinnan kannalta nimeämisellä ei ole merkitystä. Nimeä muuttujat siten kuin sinusta tuntuu luontevalta.

Koodauksen aikana koodia luetaan kriittisesti. Usein huomataan, että koodi ei ole optimaalisen tehokasta ja ohjelmassa tehdään tarpeettomia asioita. Edellisen esimerkin koodia voitaisiin parantaa (refactor) poistamalla tarpeeton pistetarkastus:

![Parannettu vuokaavio](https://github.com/Raision-seudun-koulutuskuntayhtyma/Painonhallinta/blob/main/docs/Drawings/SanityVuokaavio3.png)