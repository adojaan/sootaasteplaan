# Copilot juhised

## Üldised juhised

- Kood peab olema puhas, loetav ja hästi struktureeritud
- Kommentaarid ja dokumentatsioon peavad olema eesti keeles
- Järgi projekti olemasolevat koodistiili ja mustrit
- Tee võimalikult väikesed ja lokaalsed muudatused
- Kui muudad käitumist, kontrolli ka seotud UI- ja logikaosasid

## Kiirülevaade repost

- Eesmärk: drag-and-drop järjekorra mäng soode taastamise protsessi sammude jaoks (praegu 10 pesa + 1 erikaart). Staatiline ühe lehe rakendus ilma raamistikuta.
- Käitusaeg: kliendipoolne JavaScript. Mängu andmed on `script.js` sees inline kujul.
- Siht: Edge/Chrome/Firefox lauaarvutis, puute- ja hiiretoega. Töötab lokaalselt ja kiosk-režiimis.
- Avaldamine: Windows kiosk käivitatakse `start-kiosk.bat` või `start-kiosk-local.bat` kaudu.

## Suur pilt

- Üheleheline rakendus: kogu loogika on `script.js` sees, UI on `index.html`-is ja stiil `style.css`-is.
- Andmepõhine: `gameData` objektis on kaardid, valideerimisreeglid ja tagasiside.
- Drag-and-drop on tehtud Pointer Events API-ga, mitte HTML5 drag/drop-iga, et see töötaks ühtlaselt hiire ja puutega.
- Kiosk-režiimi seaded, logimine ja erakorraline väljumine on hoitud kesksete konfiguratsioonidena `script.js` alguses.

## Olulised failid

- `script.js` — põhiloogika:
   - `gameData.elements`: kaardid, pealkirjad, alampealkirjad, info ja erikaardi märgistus
   - `gameData.validationRules.phases`: faasipõhine valideerimine
   - `kioskConfig`: kiosk-režiimi seaded
   - `loggingConfig`: logimise endpoint
   - `handlePointerDown`, `handlePointerMove`, `handlePointerUp`, `handlePointerCancel`, `finalizeDrop`
   - `checkCompletion()`, `evaluateSequence()`
   - `animateSpecialCardToArrow()`
- `index.html` — pesad, nooled ja modaalid
- `style.css` — kujundus, sh `.card.special` ja fontide kasutus
- `log.php` — serveripoolne CSV logimine
- `statistika.php` — üldine statistika dashboard
- `dropstat.php` — detailne droppimise statistika dashboard
- `start-kiosk.bat`, `start-kiosk-local.bat`, `start-kiosk.ps1` — kiosk-käivitid
- `auto-update.bat` — Git pull + brauseri restart, kui muutusi on

## Projekti mustrid ja reeglid

- Andmeatribuutide kasutus juhib käitumist: kaartidel on `data-id`, `data-special` ja `data-slotIndex`, pesadel `data-index` ja `data-cardId`.
- Erikaarte ei panda tavalistesse pesadesse; neid saab kasutada ainult noolte vahel.
- Erikaar on taaskasutatav ja jääb pärast kasutamist alles.
- Nooled kuvatakse ainult siis, kui mõlemad kõrvalpesad on täidetud.
- Tühjendus ja lähtestamine peavad eemaldama ka noole oleku ning erikaardi visuaalse märgistuse.
- Kiosk-režiimi muudatused peavad säilitama hiire parema kliki blokeerimise, tekstivaliku keelamise ja salajase väljumise.

## Kiosk- ja käivitusfailid

| Fail | Eesmärk |
|------|---------|
| `start-kiosk.bat` | Kiosk-režiim kaug-URL-iga või käsurea argumendiga |
| `start-kiosk-local.bat` | Kiosk-režiim kohaliku `index.html`-iga |
| `start-kiosk.ps1` | PowerShelli versioon samast käivitusloogikast |
| `auto-update.bat` | Git pull, muudatuste tuvastus ja brauseri restart |

Brauserite prioriteet: Edge → Chrome → Firefox. Kasutatakse eraldi profiili, et mitte segada kasutaja põhibrauserit.

## Arendus ja debug

- Arenduseks: `python -m http.server 8000` või VS Code Live Server.
- Kiosk-testimiseks: `start-kiosk-local.bat`.
- Debugimiseks kasuta brauseri DevTools Console'i.
- Kui muudad loogikat, kontrolli vähemalt korrektset järjestust, osalist järjestust, erikaardi kasutust ja lähtestamist.

## Serveripoolsed failid

- `log.php` — võtab vastu sessioonilogisid ja lisab need CSV faili.
- `statistika.php` — näitab üldist statistikat ja ajasignaale.
- `dropstat.php` — näitab detailset droppimise statistikat, sealhulgas korrektseid, valesid ja ebaõnnestunud lohistamisi.
- CSV-formaat peab jääma kooskõlla logimise ja statistika skriptidega.

## Kohandatud fondid

- Kõik kohandatud fondid asuvad `assets/fonts/` kaustas.
- Fondid laaditakse `style.css`-is `@font-face` abil.
- Kasutus:
   - Regar Demo: mängu pealkiri
   - Bogle Bold: kaardi pealkiri
   - Bogle Regular: kaardi tekst
   - Bogle Italic: kaardi alapealkiri
- Uue fondi lisamisel pane fail `assets/fonts/` kausta ja lisa vastav `@font-face` reegel `style.css`-i.

## Märkmed AI-agendile

- Mängu andmed on nüüd inline kujul `script.js` sees, mitte eraldi JSON failis.
- Pesa ja noole struktuur on seotud mänguloogikaga, seega kontrolli arvu muutmisel ka HTML-i.
- Säilita kiosk- ja logimiskonfiguratsioonid faili alguses.
- Statistika lehed kasutavad Chart.js-i välisest CDN-ist; see on siin teadlik erand.

## Git-commiti juhised

**Tähtis:** Kõik commit'i sõnumid peavad alati olema kirjutatud **eesti keeles**.

### Juhised

1. **Kirjeldus**: Kirjuta päises lühike ja informatiivne kirjeldus; kasuta backtick'e (`), kui viitad koodile või konkreetsetele termitele.
2. **Seos vajadusega**: Kui commiti käsus antakse kaasa vajaduse number kujul `is#1234`, siis lisa see samal kujul samale reale kirjeldusega.
3. **Sisu**: Täiendavate detailide jaoks kasuta hästi struktureeritud sisuosa.
    - Kasuta selguse huvides täpploendeid (`*`).
    - Kirjelda selgelt muudatuse motivatsiooni, konteksti või tehnilisi üksikasju, kui asjakohane.
4. **Aeg**: Agendi poolt kulutatud aeg minutites. Arvuta esmalt koodimuudatustel põhinev aeg.
5. **Kuluaeg**: Inimtöö aeg. Arvuta orienteeruv aeg, kui palju kuluks keskmiselt kogenud programmeerijal tehtud töö jaoks.
6. **Töö tüüp**: Töö tüüp/silt.
7. **Staatus**: Töö olek.

Commit'i sõnumid peavad olema selged, informatiivsed ja professionaalsed, toetades loetavust ja projekti jälgitavust.

### Commiti sõnumi struktuur

Järgi commit'i sõnumites rangelt Conventional Commits formaati.
Kasuta allolevat struktuuri:

```text
<kirjeldus> [valikuline seos vajaduse IDga]
[valikuline sisu]
is #time <aeg minutites>[:kuluaeg minutites] #<töö tüüp> #<staatus>
```

### Töö tüübid

Vali üks järgmistest siltidest:

- `#P` või `#project` - eelmääratud projekti ulatuse töö
- `#F` või `#fix` - meie põhjustatud vea parandus (klientidele mittearveldatav)
- `#C` või `#change` - olemasoleva funktsionaalsuse muudatus
- `#E` või `#extra` - uus funktsionaalsus, mis pole algses ulatuses
- `#R` või `#running` - jooksev ülesanne
- `#A` või `#analyse` - analüüsi või uurimistöö

Kui mõni neist koodidest antakse kaasa commiti kirjutamise käsuga, kasuta kaasa antut. Kui ei anta kaasa, vaikimisi `#R`.

### Staatuse sildid

Lisa üks või mitu järgmist olekusilti:

- `#working` - töö käib
- `#waiting` - ootel (nt kliendi tagasiside või sõltuvused)
- `#testing` - testimisel
- `#ok` - lõpetatud ja kinnitatud
- `#close` - ülesanne suletud

Kui mõni neist koodidest antakse kaasa commiti kirjutamise käsuga, kasuta kaasa antut. Kui ei anta kaasa, vaikimisi `#working`.

### Näited

**Näide 1: Projekti töö**

```text
Biohealth uus mall is#23456
Lisatud uus mall ja uuendatud stiilid

is #time 90:120 #project #working
```

**Näide 2: Veaparandus**

```text
Parandus: kassas kuvatakse vale valuuta
Probleemi põhjustas seansi vahemälu

is #time 45 #fix #ok
```

**Näide 3: Muudatus olemasolevas funktsionaalsuses**

```text
Kasutaja otsingu optimeerimine
Lisatud indeksid ja täiustatud päringud

is #time 120 #change #testing
```

**Näide 4: Lisafunktsionaalsus**

```text
Uus aruannete ekspordi funktsionaalsus is#12345
Lisatud CSV eksport ja seadete leht

is #time 240 #extra #working
```
