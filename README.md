# Đe Sam — v1.9.2

Android aplikacija za **auto-jedinicu**: velikim slovima prikazuje u kom si mjestu, šta je ispred tebe
i gdje je sljedeća pumpa. Naselja i pumpe su ugrađeni u program, pa rade **bez interneta**.
Sav tekst je na crnogorskom.

> **Ovo nije navigacioni softver, već samo GIS informator tokom puta.** Ne računa rutu i ne daje uputstva za
> skretanje. Prikazuje podatke o mjestima, visinama i pumpama oko tebe, a GPX rutu koju sam učitaš samo iscrtava
> na mapi i pokazuje dokle si stigao.

### [⬇ Preuzmi najnoviju verziju (APK)](https://github.com/northerntribemne/dje-sam/releases/latest)

![Mapa sa učitanom rutom](slike/6-mapa.png)

## Šta prikazuje

### 1 · Gdje sam
Ime mjesta preko cijelog ekrana, sa opštinom. Ispod imena su nadmorska visina mjesta i visina na kojoj je auto,
a pri dnu sitnim slovima mjesta kroz koja si prošao.

![Gdje sam](slike/1-gdje-sam.png)

**Red iznad imena** govori gdje je mjesto u odnosu na auto. Mijenja se uživo dok voziš. Na slici piše
`↑ 344° · 357 m · +84 m`:

| Podatak | Šta znači | Na slici |
|---|---|---|
| **Strelica i stepeni** | Azimut: pravac od auta do mjesta, u odnosu na smjer vožnje. 0° je pravo ispred, 90° desno, 180° iza, 270° lijevo. | 344°: ispred, malo ulijevo |
| **Udaljenost** | Koliko je mjesto daleko, vazdušnom linijom. | 357 m |
| **Razlika visine** | Koliko je mjesto iznad (+) ili ispod (−) auta. | +84 m: mjesto je 84 m iznad auta |

Tako jednim pogledom vidiš u kom je smjeru mjesto, koliko je daleko i da li je iznad ili ispod tebe. To je korisno
kad se mjesto ne vidi sa puta, na primjer kad je iza brda, u šumi, po mraku ili u magli. Kad si na manje od
120 m od tačke mjesta, umjesto stepeni i udaljenosti piše „u centru".

**U gradu radi automatski.** Piše ime grada, a kvart ili naselje tek kad si stvarno u njemu, sa imenom grada iznad.
Kad nije sigurno u kom si kvartu, ostaje ime grada. Za ovo ne treba ništa podešavati.

![Naselje u gradu](slike/1-u-gradu.png)

**Prikaz podešavaš po svojoj mjeri** i opcije možeš da kombinuješ:

- **Izgled:** 7 kombinacija boja, 4 veličine slova i noćni prikaz
- **Koja mjesta prikazuje van grada:** gradovi, varošice, sela, zaseoci, predgrađa, kvartovi, izolovane kuće (katuni) i farme
- **Koje mjesto bira kad ih ima više:** veće ili najbliže autu
- **Koliko unaprijed hvata mjesto:** od 100 m do 10 km, a za zaseoke posebno 300, 500 ili 800 m
- **Razlika visine:** preskače mjesta koja su previše iznad ili ispod auta, od 20 do 500 m ili bez ograničenja
- **Prethodna mjesta:** zadnjih 3, 5, 8 ili 10, ili nijedno
- **Dodatno:** značajni objekti u blizini (ski-centri, manastiri, prevoji) ispod imena mjesta i trenutna brzina pored sata

### 2 · Šta je ispred
Sljedeća mjesta u smjeru vožnje i koliko ima do mraka. Kad učitaš GPX rutu, prikazuje mjesta duž nje,
preostale kilometre i procjenu vremena.

![Šta je ispred](slike/2-ispred.png)

### 3 · U blizini
Prevoji, manastiri, ski-centri, granični prelazi i aerodromi, sa udaljenošću i stranom svijeta.

![U blizini](slike/3-u-blizini.png)

### 4 · Putni računar
Pređeni put, vrijeme vožnje, prosječna i najveća brzina, visina, uspon, izlazak i zalazak sunca.

![Putni računar](slike/4-putni.png)

### 5 · Pumpe ispred
Benzinske pumpe u smjeru vožnje, najbliža prva. Uz učitanu rutu prikazuje pumpe pored nje. Oznake **0–24**
i **PLIN** stoje tamo gdje je podatak poznat.

![Pumpe ispred](slike/5-pumpe.png)

### Mapa i GPX
- Učitaš svoju GPX rutu i pratiš je na mapi: crveno je ono što je ostalo, žuto ono što je pređeno.
- Smjer rute može da se obrne (start ↔ cilj).
- Možeš da snimaš vožnju kao GPX i poslije je podijeliš.
- Podloge: topografska, standardna i tamna. Za mapu treba internet.

### Noćni prikaz
Tamno crvena slova i prigušen ekran, da ne zasljepljuje u vožnji.

![Noćni prikaz](slike/7-noc.png)
![Mapa noću](slike/8-mapa-noc.png)

## Instalacija

Treba ti auto-jedinica sa **Androidom 5.0 ili novijim** i GPS-om. Aplikacija je pravljena za položen ekran.

**Direktno na jedinici**
1. Otvori [stranicu sa verzijama](https://github.com/northerntribemne/dje-sam/releases/latest) i preuzmi `DjeSam-v1.9.2.apk`.
2. Otvori preuzeti fajl. Ako jedinica pita, dozvoli instalaciju iz nepoznatih izvora.

**Preko USB-a** (ako jedinica nema internet ili ne otvara GitHub)
1. Preuzmi APK na računaru ili telefonu i prekopiraj ga na USB.
2. Uključi USB u jedinicu, otvori ga u upravljaču fajlova i dodirni APK.

Pri prvom pokretanju dozvoli pristup lokaciji. Kratko može da piše „Pripremam bazu…".
Nova verzija se instalira preko postojeće, a podešavanja i snimci ostaju.

> Podešavaj aplikaciju dok si parkiran. Prikaz je pomoć, ne zamjena za znakove i pažnju na putu.

## Pokrivenost

15 zemalja, oko 384.000 mjesta i 42.000 pumpi:
Crna Gora, Srbija, Bosna i Hercegovina, Hrvatska, Slovenija, Sjeverna Makedonija, Kosovo, Albanija,
Mađarska, Slovačka, Poljska, Njemačka, Norveška, Švedska i Finska.

Podaci su sa OpenStreetMap-a, pa neko mjesto ili pumpa može da fali ili da bude zastarjelo.
Bez učitane rute udaljenost je vazdušna, a ne putem.

## Privatnost

- Nema naloga, reklama ni praćenja, i nema servera koji prikuplja podatke.
- Snimljene vožnje ostaju na jedinici dok ih sam ne podijeliš.
- Internet se koristi za mapu, kad se slike mape preuzimaju sa OpenStreetMap-a ili OpenTopoMap-a, i za nazive
  mjesta van pokrivenih zemalja, preko Androidovog servisa. To drugo može da se isključi u podešavanjima.
- Kad ima interneta, aplikacija traži od Androida da GPS čipu preuzme podatke o satelitima, da se signal brže uhvati.
  Preuzimanje radi sam Android, a koliko pomaže zavisi od jedinice.

## Izvori i licence

- **Naselja, objekti i pumpe:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), licenca
  [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Baza izvedena iz tih podataka dostupna je pod istom
  licencom: to je SQLite fajl `assets/places.db` unutar APK-a (APK se otvara kao ZIP).
- **Visine:** SRTM (NASA)
- **Mape:** © OpenStreetMap contributors, © [OpenTopoMap](https://opentopomap.org) (CC-BY-SA)
- **Prikaz mape:** [osmdroid](https://github.com/osmdroid/osmdroid) (Apache 2.0)

Izvorni kod aplikacije nije objavljen.

---

**English:** Đe Sam ("Where am I") is a free Android app for car head units. It shows the current place in large
letters, what is ahead, and upcoming fuel stations, using a built-in offline database for 15 European countries.
It also displays and records GPX routes.
It is not navigation software, only a GIS information display for the road: no route calculation and no turn-by-turn directions. The interface is in Montenegrin.
