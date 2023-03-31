# UI-Tiedoston kääntäminen
Komennolla `pyuic6 mainwindow.ui -o mainwindow.py` luodaan Python-tiedosto ohjelman pääikkunaa varten käyttöliittymätiedostosta (ui)

.ui -tiedostosta käänety Python-sovelluksen heikkouksena on se, että tiedoston käsin kirjoitetut esimerkit häviävät.
mikäli .ui-tiedostoa muokataan ja se käännetään uudelleen. Tämän voi estää jakamalla sovellus moduuleiksi, jossa käyttöliittymän elementit tuodaan import-komennolla varsinaisen toiminnallisen ohjelmakoodin sisältämään tiedostoon. Toinen vaihtoehto on se, että .ui-tiedostoa ei käännetä, vaan se ladataan erillisellä komennolla sovelluksen määrittelevässä luokassa.

# UI-Tiedoston lataaminen sovellukseen

Monimutkaisemmissa sovelluksissa saatetaan käyttää useita eri tiedoissa määriteltyjä .ui-tiedostoja erilaisten ikkunoiden muodostamiseen. Seuraavassa koodikatkelmassa on minimalistinen esimerkki, miten käyttöliittymä ladataan ja sen kontrollit ja indikaattorit määritellään. Kontrollilla (Control) tarkoitetaan käyttöliittymän elementtiä, johon syötetään tietoa tai jonka avulla hallitaan sovelluksen toimintaa. Indikaattori taas on elementti, joka näyttää käyttäjälle tietoja datasta tai sovelluksen tilasta.

