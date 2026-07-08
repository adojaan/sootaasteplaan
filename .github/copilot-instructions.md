# Copilot juhised

## Üldised juhised

- Kood peab olema puhas, loetav ja hästi struktureeritud
- Kommentaarid ja dokumentatsioon peavad olema eesti keeles
- Järgi projekti olemasolevat koodistiili ja mustrit

## Git-commiti juhised

**Tähtis:** Kõik commit'i sõnumid peavad alati olema kirjutatud **eesti keeles**.

### Juhised

1. **Kirjeldus**: Kirjuta päises lühike ja informatiivne kirjeldus; kasuta backtick'e (`), kui viitad koodile või konkreetsetele termitele.
2. **Seos vajadusega**: Kui commiti käsus antakse kaasa vajaduse number kujul is#1234 siis lisa see samal kujul samale reale kirjeldusega.
3. **Sisu**: Täiendavate detailide jaoks kasuta hästi struktureeritud sisuosa:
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

```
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

Kui mõni neist koodidest antakse kaasa commiti kirjutamise käsuga, kasuta kaasa antut. Kui ei anta kaasa, vaikimisi `#R`

### Staatuse sildid

Lisa üks või mitu järgmist olekusilti:

- `#working` - töö käib
- `#waiting` - ootel (nt kliendi tagasiside või sõltuvused)
- `#testing` - testimisel
- `#ok` - lõpetatud ja kinnitatud
- `#close` - ülesanne suletud

Kui mõni neist koodidest antakse kaasa commiti kirjutamise käsuga, kasuta kaasa antut. Kui ei anta kaasa, vaikimisi `#working`

### Näited

**Näide 1: Projekti töö**

```
Biohealth uus mall is#23456
Lisatud uus mall ja uuendatud stiilid

is #time 90:120 #project #working
```

**Näide 2: Veaparandus**

```
Parandus: kassas kuvatakse vale valuuta
Probleemi põhjustas seansi vahemälu

is #time 45 #fix #ok
```

**Näide 3: Muudatus olemasolevas funktsionaalsuses**

```
Kasutaja otsingu optimeerimine
Lisatud indeksid ja täiustatud päringud

is #time 120 #change #testing
```

**Näide 4: Lisafunktsionaalsus**

```
Uus aruannete ekspordi funktsionaalsus is#12345
Lisatud CSV eksport ja seadete leht

is #time 240 #extra #working
```
