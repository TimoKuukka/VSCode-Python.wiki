# Asentaminen
Visual Studio Code asennetaan osoitteesta `https://code.visualstudio.com/download`. Tarkemmat asennusohjeet löytyvät omasta dokumentaatiostamme: Tähän linkki!!!!!

# Käyttöönotto
Python-ympäristön käyttäminen Visual Studio Codessa edellyttä käytännössä muutaminen laajennusten asentamista ja PowerShell skriptien suorituksen sallimista sovelluskehittäjän työasemassa. Versionhallinnan käyttäminen edellyttää lisäksi Git-työkalujen asentamisen. Github Desktop-sovellus mahdollistaa joustavan työnkulun.

## Git
Git asennetaan osoitteesta `https://git-scm.com/`. Sivulla näkyvän tietokoneen näytössä on latauspainike, jolla asennuksen saa käynnistettyä. Git voidaan asentaa oletusasetuksin.

## Github Desktop
Sovellus asennetaan osoitteesta `https://desktop.github.com/`. Sovelluksesta on kirjauduttava Githubiin ja annettava sovellukselle oikeus käyttää etärepositoriota.

## Powershell-skriptit
Oikeudet skriptien suorittamiseen on sallittava paikallisesta tietokoneesta käsin, jotta terminaalista voidaan käynnistää skriptejä. Niillä otetaan mm. käyttöön Python-virtuaaliympäristö. Avaa PowerShell tai ISE-editori pääkäyttäjänä (Run as Administrtator) ja suorita seuraavan skriptin `Set-ExecutionPolicy`-komentosovelma (commandlet).
```
# Annetaan mahdollisuus suorittaa paikallisesti tallennettuja skriptejä
# Komennolla muokataan paikallista ryhmäkäytäntöa (Group policy)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned
```

_skripti, jolla sallitaan allekirjoittamattominen skriptien suorittaminen koneen kiintolevyltä._

## Repositorion luominen

Mikäli koodi halutaan tallentaa etärepositorioon, kuten GitHubiin, kannattaa ensin luoda etärepositorio ja siihen `.gitignore`-tiedosto estämään koodausympäristöön liittyvien tiedostojen kopioituminen.

![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/LuoRepo.png)

**Repositorion luominen RASEKO:n organisaatioon**

Valitse omistajaksi joko oma tunnus tai organisaatiosi tunnus (1), Anna repositoriolle nimi (2), määrittele julkisuudeksi Internal (3), lisää Readme.md-tiedosto (4), lisää .gitignore-tiedosto (5) ja valitse sen malliksi Python (6).

    ⚠️ Opiskelijatunnuksella ei voi tällä hetkellä vielä luoda tai käyttää Internal-repositorioita.
Private-repositorioissa on myös Wiki-sivut, joten sitä voi käyttää.
Public-repositorioon ei tarvitse määritellä käyttöoikeuksia, mutta ne ovat kenen tahansa Internet-käyttäjän löydettävissä ja luettavissa.

## Laajennukset
Visual Studio Code on koodieditori, jossa itsessään on melko vaatimattomat ominaisuudet. Laajennuksia lisäämällä siitä voidaan rakentaa erittäin tehokas ja monipuolinen työkalu ohjelmakoodin kirjoittamiseen, virheiden selvittelyyn (debugging) ja testaukseen.

### Python-laajennukset
VS Code ei sisällä valmista tukea Python-ohjelmointiin, vaan se vaatii vähintään yhden Python-laajennuksen asentamisen. Useimmat ohjelmoijat asentavat kuitenkin joukon laajennuksia, jolloin ohjelmointityö helpottuu huomattavasti.

#### Microsoft Python
Tärkein laajennus on Microsoftin tekemä Python-laajennus. Se sisältää joukon komponentteja, jotka aktivoidaan käytön aikana.
![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/1LaajennuksenAsennus.png)

**Python-laajennuksen asentaminen**

Valitse laajennukset (1) ja kirjoita hakukenttään (2) hakusanaksi `python`. Varmista, ettei sinulla ole valittuna jo asennetut laajennukset (installed). Valitse laajennus, jonka nimi pelkkä Python (3). Lue asennuksen pikaohje (4) ja käynnistä asennus (5).

Asennuksen päätyttyä ruudulle saataa tulla ilmoituksia siitä, ettei kaikkia asennukseen kuuluvia komponentteja ole otettu käyttöön tai että Python-versiota ei ole valittu.
![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/2Jupyterilmoitus.png)

`Laajennukseen liittyvän Jupyter-komponentin ilmoitus`
![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/3EiValittuPythonia.png)

Python version valinta
    ⚠️ Laajennus sisältää runsaasti erilaisia toimintoja. Lisäksi monet toiminnot käyttävät ns. moottoreita, joita on useita. Kun käytät jotain valikkotoimintoa ensimmäisen kerran, sinua pyydetään asentamaan tai ottamaan käyttöön eri toimintoja. Oletustoiminnot ovat yleensä paras ratkaisu.
![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/5FormatterEnsKerta.png)

_Ensimmäisellä käyttökerralla tuleva laajennuksen lisäyspyyntö_

Jos Python-laajennusta ei ole asennettu ja avaat tai luot Python-tiedoston (1), Visual Studio Code ehdottaa laajennuksen asentamista (2):

![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/AsennaPythonLaajennus.png)

`VS Code ilmoittaa puuttuvasta laajennuksesta`

Asennuksen jälkeen saatetaan kysyä kieliopintarkastajan (linter) asennusta (1) ja ilmoitus tiedoston uudelleen avaamisen tarpeellisuudesta. Joskus tämä edellyttää koko Visual Studio Coden käynnistämisen.
![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/LinterAsennus.png)

`Kielentarkastuskomponentin ilmoitus`

### Python snippets

Peruslaajennus ei enää sisällä Snippet-ominaisuuksia, jolloin seuraavaksi laajennukseksi kannattaa lisätä esim. `python snippets`

![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/4PythonSnippet.png)

`Snippet-laajennuksen lisääminen`

![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/SnippettityokaluKaytossa.png)

`Koodikatkelman lisäämien`

    ⚠️ Laajennuksia muokataan jatkuvasti. Uusia ominaisuuksia lisätään ja vanhoja poistetaan. Osasta laajennuksen ominaisuuksia saatetaan tehdä oma laajennus ja toisinaan rakennetaan jopa useista laajennuksista koostuvia paketteja. Kirjalliset ohjeet, videoista puhumattakaan, ovat muutaman kuukauden kuluttua vanhentuneita. Oman työaseman Visual Studio Code:n päivitysten kuvaukset kannattaakin lukea ennen niiden asentamista. Joskus siella voidaan myös kertoa jo poistetun toiminnon palauttamisesta.

    ⚠️ Laajennuksiin saattaa sisältyä myös ei-toivottuja ominaisuuksia. Esim. python snippets sisentää rumasti, joten sen tuottamaa koodia pitää muokata esim. hiiren 2-painikkeen valikosta löytyvällä Format Document-toiminnolla.

    💡 Käyttäjä voi luoda myös omia koodikatkelmia (snippet). Lisätietoja https://code.visualstudio.com/docs/editor/userdefinedsnippets Snippettejä koskevat asetukset löytyvät valikosta `File - Preferences - User Snippets`.

## Muita laajennuksia
Työtä helpottamaan voi asentaa lukuisia laajennuksia. Seuraavassa taulukossa eräitä suosittuja laajennuksia.

|Nimi |Käyttötarkoitus |Huomautukset |
|---|---|---|
|AREPL |Konsoli, joka näyttää tulostukset ja muuttujien arvot realiajassa|
|Kite |Tarjoaa lisätietoja komennoista |Opiskelijatunnuksella Pro-versio|
|Python Preview |Näyttää rakenteita graafisessa muodossa|	
|Python for VSCode |Lisänä tai vaihtoehtona perus Python-laajennukselle |Snippet-tuki, toimii myös yhdessä Python Snippets -laajennuksen kanssa. Yhdessä käytettynä sisennykset toimivat paremmin.|
|Python Docstring Generator |Apuväline koodin dokumentointiin|

![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/PythonPreview.png)

`Python-koodia Python Preview laajennuksen näyttämänä`

## Python virtuaaliympäristö
Kun olet avannut repositorion Visual Studio Codessa, ensimmäinen tehtävä on luoda projektia varten virtuaaliympäristö. Sen avulla estetään erilaisten kirjastojen latauksen mahdolliset haittavaikutukset koneeseen aikaisemmin asennettuihin Python-ohjelmiin. Ympäristö luodaan avaamalla VS Coden terminaali-ikkuna ja suorittamalla seuraava komento: `python -m venv venv`

## Virtuaaliympäristön aktivointi
Luontikomennon suorittamisen jälkeen projektihakemistoon syntyy `venv`-hakemisto. Kirjastot ladataan tämän kansion alikansioihin. Virtuaaliympäristö ei kuitenkaan ole käytettävissä, ennen kuin se on aktivoitu. Aktivointi tapahtuu `venv\scripts`-hakemistosta löytyvien aktivointiskriptien avulla. Powershell-pohjaista terminaalia käytettäessä se on `Activate.ps1`. Sen voi käynnistää hakemistopuusta hiiren 2-painikkeella ja valitsemalla `Open in integrated terminal`. Huomaa kirjoitusasu komennon suorituksessa: `&` tarkoittaa ulkoista ohjelmaa ja hakemistojen erottimena on `/` (kauttaviiva), eikä kenoviiva kuten Windows järjestelmässä yleensä.

![](https://github.com/TimoKuukka/VSCode-Python/blob/main/Docs/Pictures/VirtuaaliYmpAktivointi.png)

**Virtuaaliympäristön aktivointi**

Valitse hakemistopuusta (1) aktivointiskripti (2) ja käynnistä sen suoritus terminaalissa (3). Kun ympäristö on aktivoitunut se näkyy kehotteessa (4)

### Pylance-laajennus
Pylance muokkaa värimaailmaa siten, että muuttujat, funktiot ja modulit näkyvät erilaisilla värisävyillä.

## Workspace:n poistaminen käytöstä
Jos olet luonut vahingossa (hyväksynyt ehdotuksen) työtilan (Workspace), se saattaa sotkea `.gitignore`-märitykset ja repositorioon tulee ei-toivottuja tiedostoja. Työtilan voi poistaa käytöstä poistamalla workspaces kansion seuraavalla tavalla:

Klikkaa VSCodessa yläpalkista View ja sieltä Command Palette tai paina suoraan Ctrl+Shift+P. Kirjoita hakukenttään: >Workspaces: Remove ja hyväksy alle tuleva ehdotus: Workspaces: Remove Folder from Workspaces... Tämän jälkeen valitset poistettavaksi Workspaces kansion.

## Oletusasetusten palauttaminen
Jos olet tehnyt asetuksissa (settings.json) jossain vaiheessa sellaisia valintoja jotka vaikuttavat VSCoden käyttöön negatiivisesti, etkä löydä Googlella tai etsimällä File > Preferences > Settings -tiedostosta ongelman lähdettä, voit palautta oletusasetukset seuraavalla tavalla:

Klikkaa File > Preferences > Settings > Extensions ja vieritä alaspäin kunnes minkä tahansa asetuksen alla näet linkin: "Edit in settings.json" Klikkaa sitä, poista kaikki teksti aaltosulkeiden välistä ja tallenna tiedosto.

Pääset käsiksi settings.json tiedostoon myös työasematason kansioista:

    * Windows: %APPDATA%\Code\User\settings.json
    * macOS: $HOME/Library/Application Support/Code/User/settings.json
    * Linux: $HOME/.config/Code/User/settings.json