# Alkutoimet
Sovelluksen käyttöliittymä tehdään Qt6-työkaluilla. Niiden asennusta varten tehdään Python-virtuaaliympäristö. Sen pitää Käyttää Python 3.9 versiota, uudempia versioita ei ole tuettu PyQt6-kirjastoa käytettäessä.

## Virtuaaliympäristön luominen
Virtuaaliympäristön luominen vaatii Powershell-skriptien suoritusoikeudet Visual Studio Codea käytettäessä. Ne annetaan
Powershell-ikkunassa, joka on avattava järjestelmänvalvojana (administrator. Oikeus annetaan seuraavasti:
`Set-executionPolicy -ExecutionPolicy Remotesigned` (komento tarvitsee antaa vain vain kerran).

Virtuaaliympäristö luodaan Visual Studio Coden Powershell Terminaali-ikkunassa komennolla:
`python -m venv venv` joka luo projektin hakemistooon alihakemiston `venv`, jonne tarvittavat ulkoiset kirjastot ladataan.
Virtuaaliympäristö aktivoidaan luonnin jälkeen `venv\Scripits` -hakemistosta löytyvän `Activate.psi` -skriptin avulla. Terminaalissa voi antaa
komennon Skripts-kansiossa komennon `*.\Activate`, jolloin virtuaaliympäristö on aktiivinen. Tämän lisäksi
kannattaa tarkistaa mitä Python-tulkkia käyttää.

## PyQt6-kirjastojen asennus
PyQt6 on työpöytä sovellusten luomiseen tarkoitettu kirjasto, joka perustuu Qt Designer -ohjelmalla piirrettyjä käyttöliittymiä.

Varsinainen kirjasto asennetaan komennolla `pip install PyQt6` ja työkalut `pip install pyqt6-tools`.

`Lib\site-packages\qt6_applications\Qt\bin\designer.exe`
