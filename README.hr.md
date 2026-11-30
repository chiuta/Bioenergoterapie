# Bioenergoterapie — interaktivni tečaj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.1.3 · **Zadnje ažuriranje:** 2026-11-22

**Status:** stabilna; opisna studija (bez terapijskih tvrdnji) · **Izvan mreže:** potpuno (bez mrežnih zahtjeva)

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Obrazovni tečaj o bioenergetskoj terapiji i sustavu Pranic Healing u jednoj HTML datoteci koja radi izvan mreže. Praksa utemeljena na vjerovanju, bez znanstvenih dokaza o iscjeljenju.

**Aplikacija uživo:** https://chiuta.github.io/Bioenergoterapie/

![Screenshot](screenshot.en.png)

> **Upozorenje.** Bioenergetska terapija nije medicina i ne liječi bolesti. Energetsko polje, aura i čakre pojmovi su iz duhovnih tradicija i nisu znanstveno dokazani; ne postoje dokazi da bioenergetska terapija liječi bilo koje stanje. Nemojte odgađati niti prekidati liječenje koje je propisao liječnik. Upozorenje je trajno prikazano pri vrhu svake stranice aplikacije.

## Što je to

Aplikacija za učenje na rumunjskom jeziku o bioenergetskoj terapiji onako kako je opisuju praktičari: „ljudsko energetsko polje", povijesne prekretnice (Therapeutic Touch, Pranic Healing, tradicije qigonga i prane), pet razina sustava Pranic Healing kao pedagoški okvir, usporedbe među tradicijama, pojmovnik. Sadržaj opisuje što praktičari tvrde i ne preporučuje liječenja. Povijesni podaci i podaci o Rumunjskoj koje nisam mogao provjeriti označeni su s „[neverificat]" (neprovjereno).

## Značajke

Provjereno u kodu i u pregledniku:
- 13 odjeljaka (bočni izbornik, ☰ na mobitelu): Uvod, Povijest, Energetsko polje (sa SVG dijagramom osi čakri), pet razina obuke s vježbama, Praktične primjene, Međunarodne škole, Pojmovnik, Dnevnik, Samoprocjena.
- Pretraživanje unutar tečaja, neovisno o dijakritičkim znakovima.
- Izravne poveznice na odjeljke (na primjer `#camp`); gumb preglednika „natrag" radi među odjeljcima.
- Ispis (samo prikazani odjeljak, crno-bijelo), dijeljenje (poveznica), cijeli zaslon, držanje zaslona upaljenim (gdje preglednik to dopušta).
- Dnevnik prakse: slobodan tekst, može se preuzeti kao `.txt` i ponovno učitati iz datoteke („Încarcă (.txt)", uz potvrdu ako zamjenjuje postojeći tekst), s gumbom za umetanje datuma i vremena u bilješku i potvrdom pri brisanju. Prema zadanim postavkama ništa se ne sprema u pregledniku; lokalno čuvanje je opcija koju sami označavate.
- Samoprocjena s 10 pitanja i objašnjenjima; redoslijed odgovora miješa se pri svakom pokušaju; na kraju se pojavljuju upute na odjeljke koje treba ponovno pročitati za pogrešne odgovore.
- Poštuje `prefers-reduced-motion`; radi od širine 390 px; bez JavaScripta prikazuju se svi odjeljci.

## Korisnički vodič

1. Otvorite stranicu i odaberite odjeljak iz izbornika slijeva (na mobitelu pritisnite ☰).
2. Potražite pojam u polju za pretraživanje; pritisnite Enter ili odaberite rezultat.
3. Vježbe označene s „Exercițiu practic" (Praktična vježba) vježbe su pažnje i vizualizacije, a ne terapijski postupci.
4. U odjeljku „Jurnal" (Dnevnik) pišite bilješke i preuzmite ih (`.txt`) prije zatvaranja stranice: prema zadanim postavkama nigdje se ništa ne sprema; po želji možete označiti „Păstrează jurnalul în acest browser" (Zadrži dnevnik u ovom pregledniku).
5. U odjeljku „Autoevaluare" (Samoprocjena) odgovarajte na pitanja; „Reia testul" (Ponovi test) ponovno miješa odgovore.

## Privatnost i mreža

- Lokalna pohrana: prema zadanim postavkama aplikacija ne upisuje ništa u `localStorage`, `sessionStorage`, IndexedDB niti kolačiće, a dnevnik postoji samo u memoriji stranice. Samo ako sami označite „Păstrează jurnalul în acest browser", (nešifrirani) tekst i pokazatelj spremaju se u `localStorage` (ključevi `bioenergoterapie.jurnal.*`); uklanjanje oznake briše ih.
- Mreža: aplikacija ne šalje mrežne zahtjeve i ne sadrži vanjske poveznice; CSP (`default-src 'none'`, skripta odobrena SHA-256 sažetkom, bez `'unsafe-inline'` za skripte) blokira svako vanjsko učitavanje. U `<head>` pojavljuju se samo adrese u metapodacima Open Graph (`chiuta.github.io`), kojima aplikacija ne pristupa.
- Dopuštenja: ne traži nikakva dopuštenja. „Ecran activ" (Screen Wake Lock) i „Distribuie" (Podijeli; izbornik za dijeljenje ili međuspremnik) rade samo kada pritisnete gumbe.
- Nula telemetrije, bez računa.

## Ograničenja i upozorenja

- Nije medicinski materijal i ne zamjenjuje dijagnozu ni liječenje. Za svaki trajni simptom obratite se liječniku; aplikacija ne preporučuje nikakav postupak za bolesti.
- Energetsko polje, aura, čakre i „obojena prana" nisu znanstveno dokazani; kontrolirana istraživanja srodnih praksi (na primjer Therapeutic Touch) nisu pronašla učinkovitost iznad placeba. Spomen eksperimenta objavljenog u JAMA-i 1998. potječe iz sjećanja autora aplikacije i mora se provjeriti prije citiranja.
- Struktura od pet razina slijedi sustav Pranic Healing i nije jedina moguća organizacija područja.
- Tvrdnje o statusu bioenergetske terapije u Rumunjskoj i o „srednjoeuropskoj bioenergetskoj terapiji" označene su kao neprovjerene.
- „Daljinske" prakse prikazane su kao pretpostavka praktičara, bez dokaza o učinku.

## Pokretanje lokalno / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; ne treba internet. Za GitHub Pages objavite repozitorij (datoteka `.nojekyll` je uključena).

## Ploča s dokazima: izvori (2026-10-27)

Ploča „Što kažu dokazi" dobiva blok **Izvori** na svih 8 jezika: Rosa et al., *JAMA* 1998;279(13):1005-1010 (Therapeutic Touch); O'Mathúna, *Cochrane Database Syst Rev*, CD002766 (**povučen**, vidi dolje); Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Za Pranic Healing / bioenergetsku terapiju kao sustav nije pronađen posebni sustavni pregled: označeno kao „izvor treba nadopuniti". Bez terapijskih tvrdnji.

### Provjera izvora (2026-10-27, 2.0.2)

- **Rosa et al., JAMA 1998;279(13):1005-1010**: citat je potvrđen na stranici JAMA Network (jamanetwork.com/journals/jama/fullarticle/187390).
- **O'Mathúna, Cochraneov pregled CD002766: POVUČEN.** Stranica Cochrane Library za verziju pub6 (DOI 10.1002/14651858.CD002766.pub6) navodi: „This review has been withdrawn due to serious concerns over the validity of included studies" (obavijest od 23/08/16). Raniji tekst navodio ga je kao „2016;(5)" i sažimao njegov zaključak; oboje je uklonjeno: blok Izvori sada kaže da je pregled povučen, a sažetak ga više ne navodi kao dokaz. Ranije verzije pregleda (na primjer pub4, pretraživanja do siječnja 2014.) postoje, ali ni one se ne citiraju.
- **Jain & Mills, Int J Behav Med 2010**: naslov i DOI 10.1007/s12529-009-9062-4 potvrđeni su (zapis eScholarship); volumen, broj i stranice 17(1):1-16 NISU bili vidljivi na stranicama koje sam mogao otvoriti, pa ih autor mora ponovno potvrditi.
- Pranic Healing kao sustav: i dalje „izvor treba nadopuniti".

## Povijest / Popis promjena

### 1.3.4 — 2026-10-22
- fff-kit 1.1.4: površine dodira i minimalna veličina teksta; površine dodira/tekst ispravljeni

### 1.3.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 iteracija, zaštita od clickjackinga

### 1.3.2 — 2026-10-22
- Izvorni okviri preglednika confirm()/prompt() zamijenjeni su vlastitim dijalozima prevedenima na 8 jezika (brisanje dnevnika, zamjena pri učitavanju datoteke, ručno kopiranje poveznice).

### 1.2.0 — 2026-10-19
- U legendi dijagrama, poveznica ♪ (nova kartica) za svaki od 7 centara na Aurora (`#<chakra>`; ne pokreće zvuk), uz upozorenje: frekvencije u Aurora moderna su konvencija, nisu dio Pranic Healinga i nemaju dokazan terapijski učinak.

### 1.1.0 — 2026-10-14
- Sigurnosna kopija i označavanje podataka (fff-kit).

### 1.0.0 — 12. listopada 2026.
- Verzija i datum zadnjeg ažuriranja prikazuju se u aplikaciji (podnožje).

### 11.10.2026 (treće ažuriranje) — 11. listopada 2026.
- Dnevnik: opcija „Păstrează jurnalul în acest browser" (prema zadanim postavkama isključena, s upozorenjem da pohrana nije šifrirana; uklanjanje oznake briše spremljenu kopiju). Bez novog sadržaja o praksama ili zdravlju.

### 11.10.2026 (drugo ažuriranje) — 11. listopada 2026.
- Sigurnost: CSP sa `script-src` prema SHA-256 sažetku, bez `'unsafe-inline'` za skripte.
- Dnevnik: ponovno učitavanje iz datoteke `.txt` i umetanje datuma i vremena (dnevnik ostaje samo u memoriji stranice).
- Samoprocjena: upute na odjeljke za ponovno čitanje za pogrešna pitanja (bez novog sadržaja).

### 11.10.2026 — 11. listopada 2026.
- Pristupačnost: naslov h1 u glavnom području (onaj u bočnom izborniku bio je skriven na mobitelu); provjera axe bez povreda pri 1280 i 360 px.
- Dnevnik ostaje samo u memoriji, namjerno (privatnost); upozorenje pri napuštanju stranice i preuzimanje `.txt`.

## Licencija

MIT — vidi datoteku LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Sažetak na engleskom

Bioenergoterapie je jednodatotečni tečaj na rumunjskom jeziku, koji radi izvan mreže, o „bioenergetskoj terapiji" onako kako je opisuju praktičari, strukturiran oko razina Pranic Healinga, s poviješću, usporedbama, pojmovnikom, dnevnikom prakse i kvizom od 10 pitanja. Trajna obavijest navodi da praksa nije medicina i nema znanstvenih dokaza o iscjeljenju; energetska polja, aure i čakre nisu znanstveno dokazani. Aplikacija ne šalje mrežne zahtjeve, ne koristi pohranu preglednika i ne traži dopuštenja. Neprovjerene povijesne i lokalne tvrdnje označene su u tekstu.
