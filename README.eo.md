# Bioenergoterapie — interaga kurso

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.1.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila; priskriba studo (sen terapiaj aserto) · **Senrete:** plena (neniu reta peto)

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Eduka kurso pri bioenergia terapio kaj la sistemo Pranic Healing, en unu sola HTML-dosiero funkcianta senrete. Kredbazita praktiko, sen scienca pruvo de resanigo.

**Vivanta apo:** https://chiuta.github.io/Bioenergoterapie/

![Ekrankopio](screenshot.en.png)

> **Averto.** Bioenergia terapio ne estas medicino kaj ne kuracas malsanojn. La energia kampo, la aŭro kaj la ĉakraoj estas konceptoj el spiritaj tradicioj kaj ne estas science pruvitaj; ne ekzistas pruvo, ke bioenergia terapio resanigas ian ajn malsanon. Ne prokrastu nek ne ĉesigu kuracadon preskribitan de kuracisto. La averto estas montrata konstante supre en ĉiu paĝo de la apo.

## Kio ĝi estas

Lernoapo en la rumana pri bioenergia terapio tiel, kiel ĝin priskribas la praktikantoj: la „homa energia kampo“, historiaj ĝalonoj (Therapeutic Touch, Pranic Healing, qigong kaj la tradicioj de prano), la kvin niveloj de la sistemo Pranic Healing kiel pedagogia kadro, komparoj inter tradicioj, vortareto. La enhavo priskribas tion, kion la praktikantoj asertas, kaj ne rekomendas kuracojn. Historiaj detaloj kaj detaloj pri Rumanio, kiujn mi ne povis kontroli, estas markitaj per „[neverificat]“ (nekontrolita).

## Funkcioj

Kontrolitaj en la kodo kaj en la retumilo:
- 13 sekcioj (flanka menuo, ☰ en poŝtelefono): Enkonduko, Historio, La energia kampo (kun SVG-diagramo de la ĉakra akso), kvin trejnaj niveloj kun ekzercoj, Praktikaj aplikoj, Internaciaj lernejoj, Vortareto, Taglibro, Mem-takso.
- Serĉo en la kurso, ne sentema al supersignoj.
- Rektaj ligiloj al sekcioj (ekzemple `#camp`); la butono „reen“ de la retumilo funkcias inter sekcioj.
- Presado (nur la montrata sekcio, nigrablanke), kunhavigo (ligilo), plena ekrano, tenado de la ekrano maldorma (kie la retumilo permesas).
- Praktika taglibro: libera teksto, elŝutebla kiel `.txt` kaj reŝargebla el dosiero („Încarcă (.txt)“, kun konfirmo se ĝi anstataŭas ekzistantan tekston), kun butono por enmeti la daton kaj horon en la noton kaj konfirmo antaŭ forviŝo. Implicite nenio estas konservata en la retumilo; loka konservado estas opcio, kiun vi mem markas.
- Mem-takso kun 10 demandoj kaj klarigoj; la ordo de la respondoj estas miksata ĉe ĉiu provo; fine aperas indikoj al la sekcioj relegendaj por la malĝustaj respondoj.
- Respektas `prefers-reduced-motion`; funkcias ekde larĝo de 390 px; sen JavaScript ĉiuj sekcioj estas montrataj.

## Uzogvidilo

1. Malfermu la paĝon kaj elektu sekcion el la maldekstra menuo (en poŝtelefono premu ☰).
2. Serĉu terminon en la serĉkampo; premu Enter aŭ elektu rezulton.
3. La ekzercoj markitaj per „Exercițiu practic“ (Praktika ekzerco) estas ekzercoj de atento kaj bildigo, ne terapiaj proceduroj.
4. En „Jurnal“ (Taglibro) skribu notojn kaj elŝutu ilin (`.txt`) antaŭ ol fermi la paĝon: implicite nenio estas konservata ie ajn; laŭvole vi povas marki „Păstrează jurnalul în acest browser“ (Konservi la taglibron en ĉi tiu retumilo).
5. En „Autoevaluare“ (Mem-takso) respondu la demandojn; „Reia testul“ (Refari la teston) denove miksas la respondojn.

## Privateco kaj reto

- Loka konservado: implicite la apo skribas nenion en `localStorage`, `sessionStorage`, IndexedDB aŭ kuketoj, kaj la taglibro ekzistas nur en la memoro de la paĝo. Nur se vi mem markas „Păstrează jurnalul în acest browser“, la (neĉifrita) teksto kaj indikilo estas konservataj en `localStorage` (ŝlosiloj `bioenergoterapie.jurnal.*`); malmarki ilin forigas.
- Reto: la apo faras neniujn retajn petojn kaj enhavas neniujn eksterajn ligilojn; CSP (`default-src 'none'`, la skripto rajtigita per SHA-256-haŝo, sen `'unsafe-inline'` por skriptoj) blokas ĉian eksteran ŝargadon. En `<head>` aperas nur adresoj en la metadatumoj Open Graph (`chiuta.github.io`), al kiuj la apo ne aliras.
- Permesoj: ĝi petas neniujn permesojn. „Ecran activ“ (Screen Wake Lock) kaj „Distribuie“ (Kunhavigi; kunhaviga menuo aŭ poŝo) funkcias nur kiam vi premas la butonojn.
- Nula telemetrio, neniuj kontoj.

## Limoj kaj avertoj

- Ĝi ne estas medicina materialo kaj ne anstataŭas diagnozon aŭ kuracadon. Ĉe ĉiu daŭra simptomo, konsultu kuraciston; la apo rekomendas neniun proceduron kontraŭ malsanoj.
- La energia kampo, la aŭro, la ĉakraoj kaj la „kolora prano“ ne estas science pruvitaj; kontrolitaj esploroj pri rilataj praktikoj (ekzemple Therapeutic Touch) trovis neniun efikecon preter placebo. La mencio de eksperimento publikigita en JAMA en 1998 venas el la memoro de la aŭtoro de la apo kaj devas esti kontrolita antaŭ ol esti citata.
- La kvinnivela strukturo sekvas la sistemon Pranic Healing kaj ne estas la sola ebla organizo de la kampo.
- La asertoj pri la stato de bioenergia terapio en Rumanio kaj pri la „centreŭropa bioenergia terapio“ estas markitaj nekontrolitaj.
- „Malproksimaj“ praktikoj estas prezentitaj kiel premiso de la praktikantoj, sen pruvo de efiko.

## Loka / senreta ruligo

Elŝutu `index.html` kaj malfermu ĝin en retumilo; ĝi ne bezonas interreton. Por GitHub Pages, publikigu la deponejon (la dosiero `.nojekyll` estas inkluzivita).

## Pruva panelo: fontoj (2026-10-27)

La panelo „Kion diras la pruvoj“ ricevas blokon **Fontoj** en ĉiuj 8 lingvoj: Rosa et al., *JAMA* 1998;279(13):1005-1010 (Therapeutic Touch); O'Mathúna, *Cochrane Database Syst Rev*, CD002766 (**retirita**, vidu sube); Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Por Pranic Healing / bioenergoterapio kiel sistemo oni ne trovis dediĉitan sisteman recenzon: markite „fonto kompletigenda“. Neniu terapia aserto.

### Kontrolo de fontoj (2026-10-27, 2.0.2)

- **Rosa et al., JAMA 1998;279(13):1005-1010**: citaĵo konfirmita en la paĝo de JAMA Network (jamanetwork.com/journals/jama/fullarticle/187390).
- **O'Mathúna, Cochrane-recenzo CD002766: RETIRITA.** La paĝo de la Cochrane Library de la versio pub6 (DOI 10.1002/14651858.CD002766.pub6) deklaras: „This review has been withdrawn due to serious concerns over the validity of included studies“ (avizo datita 23/08/16). La pli frua teksto citis ĝin kiel „2016;(5)“ kaj resumis ĝian konkludon; ambaŭ estas forigitaj: la bloko Fontoj nun diras, ke la recenzo estis retirita, kaj la resumo ne plu invokas ĝin kiel pruvon. Pli fruaj versioj de la recenzo (ekz. pub4, serĉoj ĝis januaro 2014) ekzistas, sed ankaŭ ili ne estas citataj.
- **Jain & Mills, Int J Behav Med 2010**: titolo kaj DOI 10.1007/s12529-009-9062-4 konfirmitaj (rekordo de eScholarship); la volumo, numero kaj paĝoj 17(1):1-16 NE estis videblaj en la paĝoj, kiujn mi povis malfermi, tial ili restas rekonfirmendaj de la aŭtoro.
- Pranic Healing kiel sistemo: ankoraŭ „fonto kompletigenda“.

## Historio / Ŝanĝoprotokolo

### 1.3.4 — 2026-10-22
- fff-kit 1.1.4: tuŝcelaj areoj kaj minimuma teksta grandeco; tuŝcelaj areoj/teksto korektitaj

### 1.3.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracioj, protekto kontraŭ clickjacking

### 1.3.2 — 2026-10-22
- La denaskaj dialogoj confirm()/prompt() de la retumilo anstataŭigitaj per propraj dialogoj tradukitaj en la 8 lingvojn (forviŝo de la taglibro, anstataŭigo ĉe ŝargado de dosiero, mana kopio de ligilo).

### 1.2.0 — 2026-10-19
- En la legendo de la diagramo, ligilo ♪ (nova langeto) por ĉiu el la 7 centroj al Aurora (`#<chakra>`; ĝi ne startigas la sonon), kun averto: la frekvencoj en Aurora estas moderna konvencio, ne apartenas al Pranic Healing kaj ne havas pruvitan terapian efikon.

### 1.1.0 — 2026-10-14
- Sekurkopio kaj markado de datumoj (fff-kit).

### 1.0.0 — 12 oktobro 2026
- La versio kaj la dato de la lasta ĝisdatigo estas montrataj en la apo (piedlinio).

### 11.10.2026 (tria ĝisdatigo) — 11 oktobro 2026
- Taglibro: opcio „Păstrează jurnalul în acest browser“ (implicite malŝaltita, kun averto, ke la konservado ne estas ĉifrita; malmarki forigas la konservitan kopion). Neniu nova enhavo pri praktikoj aŭ sano.

### 11.10.2026 (dua ĝisdatigo) — 11 oktobro 2026
- Sekureco: CSP kun `script-src` per SHA-256-haŝo, sen `'unsafe-inline'` por skriptoj.
- Taglibro: reŝargo el dosiero `.txt` kaj enmeto de dato kaj horo (la taglibro restas nur en la memoro de la paĝo).
- Mem-takso: indikoj al la sekcioj relegendaj por malĝustaj demandoj (sen nova enhavo).

### 11.10.2026 — 11 oktobro 2026
- Alirebleco: titolo h1 en la ĉefa areo (tiu en la flanka menuo estis kaŝita en poŝtelefono); kontrolo per axe sen malobservoj je 1280 kaj 360 px.
- La taglibro restas nur en la memoro, intence (privateco); averto dum forlaso de la paĝo kaj elŝuto de `.txt`.

## Licenco

MIT — vidu la dosieron LICENSE.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Resumo en Esperanto

Bioenergoterapie estas unudosiera, senreta kurso en la rumana lingvo pri „bioenergia terapio“ tiel, kiel ĝin priskribas la praktikantoj, strukturita ĉirkaŭ la niveloj de Pranic Healing, kun historio, komparoj, vortareto, praktika taglibro kaj kvizo de 10 demandoj. Konstanta avizo deklaras, ke la praktiko ne estas medicino kaj ne havas sciencan pruvon de resanigo; energiaj kampoj, aŭroj kaj ĉakraoj ne estas science pruvitaj. La apo faras neniujn retajn petojn, uzas neniun konservejon de la retumilo kaj petas neniujn permesojn. Nekontrolitaj historiaj kaj lokaj asertoj estas markitaj en la teksto.
