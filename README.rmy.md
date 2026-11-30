# Bioenergoterapie — interaktivno kurso

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.1.3 · **Applicit ando agorutno cesto:** 2026-11-22

**Statuto:** stabilno; deskriptivno sikljovipen (bi terapeutike pretenzie) · **Offline:** kompleto (bi mrežake kerdimata)

Čhiba e interfejsoski: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Edukativno kurso pr bioenergetikani terapia thaj pr sistemo Pranic Healing, ande jekh HTML file, offline. Jekh practika pe pačajipen, bi nište sikade dovade kaj sasljarel.

**Aplikacia live:** https://chiuta.github.io/Bioenergoterapie/

![Screenshot](screenshot.en.png)

> **Dikhipen.** E bioenergetikani terapia naj e duvaibaski thaj na sasljarel nasvalimata. O energetikano them, e aura thaj e čakre si koncepte katar e duhovnikane tradicie thaj nane sikade nauke; naj dovada kaj e bioenergetikani terapia sasljarel varesavo nasvalipen. Ma ačhav ni ma phagav o sasljaripen so ela mothovdo katar o doktori. O dikhipen si sikado nonstop ando opre kotor pe sa i rig e aplikaciakoro.

## So si

Jekh aplikacia sikljovipnaski ande romani čhiba (rumunikani) pr bioenergetikani terapia sar la phenen e practikantura: o „manušikano energetikano them", istorikane peršipena (Therapeutic Touch, Pranic Healing, qigong thaj e prana tradicie), e panč nivelura e sistemoske Pranic Healing sar pedagogikano frame, paćivipena maškar e tradicie, jekh glosaro. O sikavipen phenel so phenen e practikantura thaj na rekomandil sasljarimata. E istorikane detalie thaj e detalie pr Romania save na šaj te verifikinav si merkime „[neverificat]" (na verifikimo).

## Funkcie

Verifikimo ando kodo thaj ando browseri:
- 13 sekcie (meniu pe rig, ☰ pr mobilo): Introdukcia, Istoria, O energetikano them (e SVG diagrama e chakrakere axiako), panč nivelura sikljovipnaske e egzercisurença, Practikane aplikacie, Internacionale školi, Glosaro, Jurnalo, Autoevaluacia.
- Rodipen ando kurso, bi diferencia maškar e diakritike.
- Direktne linkuri ke sekcie (sar misal `#camp`); o buton „pale" e browserosko lel pe maškar e sekcie.
- Printimo (numai i sekcia sikadi, parni-kalo), irinipen (link), sa o ekrano, ekrano ando pherdo (kaj o browseri mukhel).
- Jurnalo e practikako: slobodo text, šaj te lel pe sar `.txt` thaj te uštavel pe katar file („Încarcă (.txt)", e konfirmaciaja te thol pe opre o text so si), e butonea te thol pe o dies thaj o cirdo ando notiti thaj konfirmacia kana si mekhlo. Sar standardo nište na ružil ando browseri; o lokalo ažutipen si opcia save korkoro markin.
- Autoevaluacia e 10 pučipnaça thaj explicacie; i rig e jevapenge si mešti sa ke cheribe; ando agor ikljon penge e sekcie save te pale genes pr e bilačhe jevapa.
- Respektil `prefers-reduced-motion`; kerel buti katar 390 px bariba; bi JavaScript sa e sekcie si sikade.

## Ghid e manušeske

1. Putar i pagina thaj alosar jekh sekcia andar o meniu pe čhuči rig (pr mobilo, ačhav ☰).
2. Rod jekh termeno ando field e rodipnaske; ačhav Enter vaj alosar jekh rezultato.
3. E egzercisurja merkime „Exercițiu practic" (Practikano egzercisi) si egzercisurja e dikhipnaske thaj e vizualizaciaki, na terapeutike procedure.
4. Ando „Jurnal" (Jurnalo), ciri notiti thaj uštav len (`.txt`) angla te phandes i pagina: sar standardo nište na ružil khanikaj; opcionalo šaj te markis „Păstrează jurnalul în acest browser" (Ažutisar o jurnalo ando kava browseri).
5. Ando „Autoevaluare" (Autoevaluacia), jevapin pe pučipena; „Reia testul" (Pale o test) pale mešel e jevapen.

## Privatnipen thaj mreža

- Lokalo ažutipen: sar standardo e aplikacia nište na ciril ando `localStorage`, `sessionStorage`, IndexedDB vaj cookies, thaj o jurnalo si numai ando memoria e paginako. Numai te korkoro markis „Păstrează jurnalul în acest browser" ružin pe o text (bi šifrimo) thaj jekh sinjalo ando `localStorage` (cheile `bioenergoterapie.jurnal.*`); te iklis o marko, našavel pe len.
- Mreža: e aplikacia na kerel ni jekh mrežako kerdipen thaj na ovel ni jekh avrutni link; jekh CSP (`default-src 'none'`, o skripto autorizimo katar o hash SHA-256, bi `'unsafe-inline'` pr skripte) phandel sa e avrutne ladipena. Ande `<head>` si numai e adrese ande metadata Open Graph (`chiuta.github.io`), save na pirel e aplikacia.
- Permisie: na manglel ni jekh permisia. „Ecran activ" (Screen Wake Lock) thaj „Distribuie" (Irinipen; meniu e irinipnaskoro vaj clipboard) kerel buti numai kana ačhes e butonen.
- Zero telemetria, bi kontura.

## Limite thaj dikhipena

- Naj medikalo material thaj na ovel pe diagnoza vaj sasljaripen. Pr sa o simptomo so ačhel, dža ko doktori; e aplikacia na rekomandil ni jekh procedura pr nasvalimata.
- O energetikano them, e aura, e čakre thaj o „rangime prana" nane sikade nauke; i kontrolimi research pr practike so si pashe (sar misal Therapeutic Touch) na arakhlja efikasitate maj but sar e placebo. O phenipen pr jekh experimento publikimo ando JAMA ando 1998 avel katar i godi e autorosko e aplikaciakoro thaj trubul te verifikil angla te ovel citirimo.
- I struktura pe panč nivelura phirel pala o sistemo Pranic Healing thaj naj i jekhi šajutni organizacia e fieldosko.
- E pretenzie pr o statuto e bioenergetikane terapiako ande Romania thaj pr „bioenergoterapia ande Centralno Europa" si merkime sar na verifikime.
- E „dur" practike si sikade sar premisa e practikanturenge, bi dovada e efektosko.

## Chalaripen lokalo / offline

Ladin `index.html` thaj putar les ando browseri; na manglel internet. Pr GitHub Pages, publikin o repozitorio (o file `.nojekyll` si ande).

## Panelo e dovadengo: surse (2026-10-27)

O panelo „So phenel i dovada" lel jekh bloko **Surse** ande sa e 8 čhiba: Rosa et al., *JAMA* 1998;279(13):1005-1010 (Therapeutic Touch); O'Mathúna, *Cochrane Database Syst Rev*, CD002766 (**withdrawn**, dik tele); Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Pr Pranic Healing / bioenergoterapia sar sistemo na arakhlja pe ni jekh dedikimi sistematikani review: merkimo „sursa te ovel pherdi". Ni jekh terapeutiko pretenzia.

### Verifikacia e sursenge (2026-10-27, 2.0.2)

- **Rosa et al., JAMA 1998;279(13):1005-1010**: i citacia si konfirmimi pr i pagina JAMA Network (jamanetwork.com/journals/jama/fullarticle/187390).
- **O'Mathúna, Cochrane review CD002766: WITHDRAWN.** I pagina Cochrane Library e versiaki pub6 (DOI 10.1002/14651858.CD002766.pub6) phenel: „This review has been withdrawn due to serious concerns over the validity of included studies" (notica katar 23/08/16). O purano text la citisarda sar „2016;(5)" thaj ankalda o agor; duj si ikalde: o bloko Surse phenel akana kaj i review sas withdrawn thaj o rezumato na vičinel la maj dovada. Si maj purane versie e review (sar misal pub4, rodipena dži ko januaro 2014), numa na si citime ni von.
- **Jain & Mills, Int J Behav Med 2010**: o titlo thaj o DOI 10.1007/s12529-009-9062-4 konfirmime (e record eScholarship); o volumo, o numero thaj e paginge 17(1):1-16 NA sas dikhle pr e pagine save šaj putardem, so atunči si te konfirmil pale o autori.
- Pranic Healing sar sistemo: ačhel „sursa te ovel pherdi".

## Istoria / Changelog

### 1.3.4 — 2026-10-22
- fff-kit 1.1.4: zonke pipe e ushte thaj minimalno bariba e textosko; zonke pipe/textos thodine mištes

### 1.3.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 iteracie, aračhipen e clickjackingistar

### 1.3.2 — 2026-10-22
- E boxe nativne e browserosko confirm()/prompt() si tradusime pe peske dialoge tradusime ande 8 čhiba (čhuripen e jurnaloskoro, tradipen pe opre kana si ladino file, linkosko kopiripen manualo).

### 1.2.0 — 2026-10-19
- Ande legenda e diagramako, jekh link ♪ (nevo tab) pr sa o 7 centre ko Aurora (`#<chakra>`; na startil o zuralo); e dikhipnaça: e frekvence ando Aurora si jekh moderno konvencia, na si kotor katar Pranic Healing thaj naj len dovedimo terapeutikano efekto.

### 1.1.0 — 2026-10-14
- Backup thaj markipen e datengo (fff-kit).

### 1.0.0 — 12 oktobro 2026
- I versia thaj o dies e agorutne applicitnaske si sikade ande aplikacia (ando talpa).

### 11.10.2026 (trito applicit) — 11 oktobro 2026
- Jurnalo: opcia „Păstrează jurnalul în acest browser" (našti sar standardo, e dikhipnaça kaj o ažutipen naj šifrimo; te iklis o marko, našavel pe i ažutimi kopia). Ni jekh nevo content pr practike vaj sastipen.

### 11.10.2026 (dujto applicit) — 11 oktobro 2026
- Siguripen: CSP e `script-src` pala hash SHA-256, bi `'unsafe-inline'` pr skripte.
- Jurnalo: pale ladipen katar jekh file `.txt` thaj thodipen e diesosko thaj e cirdoskoro (o jurnalo ačhel numai ando memoria e paginako).
- Autoevaluacia: sinjalura ke sekcie save te pale genes pr e pučipena bilačhe (bi nevo content).

### 11.10.2026 — 11 oktobro 2026
- Accessibility: titlo h1 ando kerdo kotor (o katar o meniu pe rig sas garado pr mobilo); verifikacia axe bi violacie pr 1280 thaj 360 px.
- O jurnalo ačhel numai ando memoria, kerdo so kamlas (privatnipen); dikhipen kana mukhes i pagina thaj ladipen `.txt`.

## Licenca

MIT — dik o file LICENSE.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Rezumato ande English

Bioenergoterapie si jekh kurso ande jekh file, offline, ande romani (rumunikani) čhiba, pr „bioenergetikani terapia" sar la phenen e practikantura, kerdo pe e nivelura Pranic Healing, e istoriaça, paćivipenaça, glosaroça, jurnaloça e practikako thaj jekh kvizo e 10 pučipnençe. Jekh permanentno notica phenel kaj i practika naj duvaibaski thaj naj ni jekh sikado nauke dovada e sasljaripnaski; e energetikane themura, e aure thaj e čakre nane sikade nauke. E aplikacia na kerel mrežake kerdimata, na užarel o ažutipen e browserosko thaj na mangel permisie. E na verifikime istorikane thaj lokale pretenzie si merkime ando text.
