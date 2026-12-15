# Bioenergoterapie — kurs interaktiv

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.1.3 · **Përditësimi i fundit:** 22 nëntor 2026

**Statusi:** i qëndrueshëm; studim përshkrues (pa pretendime terapeutike) · **Jashtë linje:** plotësisht (pa kërkesa rrjeti)

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Një kurs edukativ mbi terapinë bioenergjetike dhe sistemin Pranic Healing, në një skedar të vetëm HTML jashtë linje. Një praktikë e bazuar te besimi, pa prova shkencore të shërimit.

**Aplikacioni live:** https://chiuta.github.io/Bioenergoterapie/

![Pamja e ekranit](screenshot.en.png)

> **Paralajmërim.** Terapia bioenergjetike nuk është mjekësi dhe nuk shëron sëmundje. Fusha energjetike, aura dhe çakrat janë koncepte nga tradita shpirtërore dhe nuk janë provuar shkencërisht; nuk ka prova që terapia bioenergjetike shëron ndonjë gjendje. Mos e vono dhe mos e ndërprit një trajtim të përshkruar nga mjeku. Paralajmërimi shfaqet përherë në krye të çdo faqeje të aplikacionit.

## Çfarë është

Një aplikacion mësimor në gjuhën rumune mbi terapinë bioenergjetike ashtu siç e përshkruajnë praktikuesit: "fusha energjetike njerëzore", momente historike (Therapeutic Touch, Pranic Healing, traditat e qigong-ut dhe të pranës), pesë nivelet e sistemit Pranic Healing si kuadër pedagogjik, krahasime mes traditave, një fjalor. Përmbajtja përshkruan atë që pretendojnë praktikuesit dhe nuk rekomandon trajtime. Detajet historike dhe ato për Rumaninë që nuk i kam mundur t'i verifikoj shënohen me "[neverificat]" (e paverifikuar).

## Veçoritë

Kontrolluar në kod dhe në shfletues:
- 13 seksione (menu anësore, ☰ në celular): Hyrje, Historia, Fusha energjetike (me një diagram SVG të boshtit të çakrave), pesë nivele trajnimi me ushtrime, Zbatime praktike, Shkolla ndërkombëtare, Fjalori, Ditari, Vetëvlerësimi.
- Kërkim brenda kursit, që nuk i dallon shenjat diakritike.
- Lidhje të drejtpërdrejta me seksionet (për shembull `#camp`); butoni "mbrapa" i shfletuesit funksionon mes seksioneve.
- Printim (vetëm seksioni i shfaqur, bardhezi), ndarje (lidhje), ekran i plotë, mbajtja e ekranit të ndezur (aty ku e lejon shfletuesi).
- Ditari i praktikës: tekst i lirë, i shkarkueshëm si `.txt` dhe i ringarkueshëm nga një skedar ("Încarcă (.txt)", me konfirmim nëse zëvendëson tekstin ekzistues), me një buton për të futur datën dhe orën në shënim dhe një konfirmim gjatë fshirjes. Si parazgjedhje asgjë nuk ruhet në shfletues; ruajtja lokale është një opsion që e shënon vetë.
- Vetëvlerësim me 10 pyetje dhe shpjegime; renditja e përgjigjeve përzihet në çdo përpjekje; në fund shfaqen drejtime për seksionet që duhen rilexuar për përgjigjet e gabuara.
- Respekton `prefers-reduced-motion`; funksionon nga gjerësia 390 px; pa JavaScript shfaqen të gjitha seksionet.

## Udhëzues për përdoruesin

1. Hap faqen dhe zgjidh një seksion nga menuja në të majtë (në celular shtyp ☰).
2. Kërko një term në fushën e kërkimit; shtyp Enter ose zgjidh një rezultat.
3. Ushtrimet e shënuara "Exercițiu practic" (Ushtrim praktik) janë ushtrime vëmendjeje dhe vizualizimi, jo procedura terapeutike.
4. Te "Jurnal" (Ditari), shkruaj shënime dhe shkarkoji (`.txt`) para se ta mbyllësh faqen: si parazgjedhje asgjë nuk ruhet askund; opsionalisht mund të shënosh "Păstrează jurnalul în acest browser" (Ruaje ditarin në këtë shfletues).
5. Te "Autoevaluare" (Vetëvlerësimi), përgjigju pyetjeve; "Reia testul" (Përsërite testin) i përzien sërish përgjigjet.

## Privatësia dhe rrjeti

- Ruajtja lokale: si parazgjedhje aplikacioni nuk shkruan asgjë në `localStorage`, `sessionStorage`, IndexedDB ose cookies, dhe ditari ekziston vetëm në kujtesën e faqes. Vetëm nëse ti vetë shënon "Păstrează jurnalul în acest browser" ruhen në `localStorage` teksti (i pashifruar) dhe një tregues (çelësat `bioenergoterapie.jurnal.*`); heqja e shënimit i fshin.
- Rrjeti: aplikacioni nuk bën kërkesa rrjeti dhe nuk përmban lidhje të jashtme; një CSP (`default-src 'none'`, skripti i autorizuar me hash SHA-256, pa `'unsafe-inline'` për skripte) bllokon çdo ngarkim të jashtëm. Në `<head>` shfaqen vetëm adresa në metadatat Open Graph (`chiuta.github.io`), të cilave aplikacioni nuk u qaset.
- Lejet: nuk kërkon asnjë leje. "Ecran activ" (Screen Wake Lock) dhe "Distribuie" (Ndaj; menu ndarjeje ose clipboard) funksionojnë vetëm kur shtyp butonat.
- Zero telemetri, pa llogari.

## Kufizime dhe paralajmërime

- Nuk është material mjekësor dhe nuk zëvendëson diagnozën ose trajtimin. Për çdo simptomë të vazhdueshme, shko te mjeku; aplikacioni nuk rekomandon asnjë procedurë për sëmundjet.
- Fusha energjetike, aura, çakrat dhe "prana me ngjyra" nuk janë provuar shkencërisht; kërkimi i kontrolluar mbi praktika të ngjashme (për shembull Therapeutic Touch) nuk ka gjetur efikasitet përtej placebos. Përmendja e një eksperimenti të botuar në JAMA në 1998 vjen nga kujtesa e autorit të aplikacionit dhe duhet verifikuar para se të citohet.
- Struktura me pesë nivele ndjek sistemin Pranic Healing dhe nuk është organizimi i vetëm i mundshëm i fushës.
- Pretendimet për statusin e terapisë bioenergjetike në Rumani dhe për "terapinë bioenergjetike të Evropës Qendrore" shënohen si të paverifikuara.
- Praktikat "në distancë" paraqiten si premisë e praktikuesve, pa prova efekti.

## Ekzekutimi lokal / jashtë linje

Shkarko `index.html` dhe hape në një shfletues; nuk ka nevojë për internet. Për GitHub Pages, publiko depon (skedari `.nojekyll` është i përfshirë).

## Paneli i provave: burimet (2026-10-27)

Paneli "Çfarë thonë provat" merr një bllok **Burime** në të 8 gjuhët: Rosa et al., *JAMA* 1998;279(13):1005-1010 (Therapeutic Touch); O'Mathúna, *Cochrane Database Syst Rev*, CD002766 (**e tërhequr**, shih më poshtë); Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Për Pranic Healing / bioenergoterapinë si sistem nuk u gjet asnjë rishikim sistematik i veçantë: shënuar si "burim për t'u plotësuar". Asnjë pretendim terapeutik.

### Kontrolli i burimeve (2026-10-27, 2.0.2)

- **Rosa et al., JAMA 1998;279(13):1005-1010**: citimi u konfirmua në faqen e JAMA Network (jamanetwork.com/journals/jama/fullarticle/187390).
- **O'Mathúna, rishikimi Cochrane CD002766: I TËRHEQUR.** Faqja e Cochrane Library e versionit pub6 (DOI 10.1002/14651858.CD002766.pub6) thotë: "This review has been withdrawn due to serious concerns over the validity of included studies" (njoftim me datë 23/08/16). Teksti i mëparshëm e citonte si "2016;(5)" dhe përmblidhte përfundimin e tij; të dyja janë hequr: blloku Burime tani thotë se rishikimi u tërhoq dhe përmbledhja nuk e përmend më si provë. Ekzistojnë versione më të hershme të rishikimit (p.sh. pub4, kërkime deri në janar 2014), por as ato nuk citohen.
- **Jain & Mills, Int J Behav Med 2010**: titulli dhe DOI 10.1007/s12529-009-9062-4 u konfirmuan (regjistrimi eScholarship); vëllimi, numri dhe faqet 17(1):1-16 NUK dukeshin në faqet që munda t'i hap, ndaj mbeten për t'u rikonfirmuar nga autori.
- Pranic Healing si sistem: ende "burim për t'u plotësuar".

## Historia / Regjistri i ndryshimeve

### 1.3.4 — 2026-10-22
- fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit; u rregulluan objektivat e prekjes/teksti

### 1.3.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking

### 1.3.2 — 2026-10-22
- Kutitë natyrore confirm()/prompt() të shfletuesit u zëvendësuan me dialogë të veçantë të përkthyer në 8 gjuhë (fshirja e ditarit, zëvendësimi i tij gjatë ngarkimit të një skedari, kopjimi manual i lidhjes).

### 1.2.0 — 2026-10-19
- Në legjendën e diagramit, një lidhje ♪ (skedë e re) për secilin nga 7 qendrat drejt Aurora (`#<chakra>`; nuk e nis tingullin), me paralajmërim: frekuencat në Aurora janë një konventë moderne, nuk janë pjesë e Pranic Healing dhe nuk kanë efekt terapeutik të provuar.

### 1.1.0 — 2026-10-14
- Kopje rezervë dhe etiketim i të dhënave (fff-kit).

### 1.0.0 — 12 tetor 2026
- Versioni dhe data e përditësimit të fundit shfaqen në aplikacion (fundi i faqes).

### 11.10.2026 (përditësimi i tretë) — 11 tetor 2026
- Ditari: opsioni "Păstrează jurnalul în acest browser" (i çaktivizuar si parazgjedhje, me paralajmërim se ruajtja nuk është e shifruar; heqja e shënimit e fshin kopjen e ruajtur). Asnjë përmbajtje e re për praktika ose shëndetin.

### 11.10.2026 (përditësimi i dytë) — 11 tetor 2026
- Siguria: CSP me `script-src` sipas hash-it SHA-256, pa `'unsafe-inline'` për skripte.
- Ditari: ringarkim nga një skedar `.txt` dhe futja e datës dhe orës (ditari mbetet vetëm në kujtesën e faqes).
- Vetëvlerësimi: drejtime për seksionet që duhen rilexuar për pyetjet e gabuara (pa përmbajtje të re).

### 11.10.2026 — 11 tetor 2026
- Qasshmëria: titull h1 në zonën kryesore (ai në menunë anësore ishte i fshehur në celular); kontroll axe pa shkelje në 1280 dhe 360 px.
- Ditari mbetet vetëm në kujtesë, me qëllim (privatësi); paralajmërim gjatë largimit nga faqja dhe shkarkim `.txt`.

## Licenca

MIT — shih skedarin LICENSE.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Përmbledhje në anglisht

Bioenergoterapie është një kurs me një skedar të vetëm, jashtë linje, në gjuhën rumune mbi "terapinë bioenergjetike" ashtu siç e përshkruajnë praktikuesit, i strukturuar rreth niveleve të Pranic Healing, me histori, krahasime, fjalor, ditar praktike dhe një kuiz me 10 pyetje. Një njoftim i përhershëm thotë se praktika nuk është mjekësi dhe nuk ka prova shkencore të shërimit; fushat energjetike, auret dhe çakrat nuk janë provuar shkencërisht. Aplikacioni nuk bën kërkesa rrjeti, nuk përdor ruajtjen e shfletuesit dhe nuk kërkon leje. Pretendimet historike dhe lokale të paverifikuara shënohen në tekst.
