# Bioenergoterapie — cursus interactivus

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.1.3 · **Postrema renovatio:** 2026-11-22

**Status:** stabilis; studium descriptivum (sine assertionibus therapeuticis) · **Sine rete:** plene (nullae petitiones retis)

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Cursus eruditivus de therapia bioenergetica et de systemate Pranic Healing, in uno tantum fasciculo HTML sine rete operante. Usus fide nitens, sine ullo argumento scientifico sanationis.

**Applicatio viva:** https://chiuta.github.io/Bioenergoterapie/

![Imago screni](screenshot.en.png)

> **Monitum.** Therapia bioenergetica medicina non est neque morbos curat. Campus energiae, aura et chakrae notiones sunt ex traditionibus spiritalibus et scientifice demonstratae non sunt; nullum est argumentum therapiam bioenergeticam ullam valetudinem sanare. Curationem a medico praescriptam ne differas neque intermittas. Monitum perpetuo in summa omni pagina applicationis ostenditur.

## Quid sit

Applicatio discendi Romanice de therapia bioenergetica, ut a practicantibus describitur: „campus energiae humanus“, res historiae notabiles (Therapeutic Touch, Pranic Healing, qigong et traditiones pranae), quinque gradus systematis Pranic Healing ut compages paedagogica, comparationes inter traditiones, glossarium. Contentum describit quae practicantes asserunt neque curationes commendat. Singula historica et singula de Romania, quae verificare non potui, notantur per „[neverificat]“ (non verificatum).

## Facultates

In codice et in navigatro probatae:
- 13 sectiones (menu laterale, ☰ in telephono mobili): Introductio, Historia, Campus energiae (cum diagrammate SVG axis chakrarum), quinque gradus institutionis cum exercitiis, Applicationes practicae, Scholae internationales, Glossarium, Ephemeris, Autoaestimatio.
- Quaestio intra cursum, signa diacritica non curans.
- Nexus directi ad sectiones (exempli gratia `#camp`); bulla „retro“ navigatri inter sectiones operatur.
- Impressio (sola sectio ostensa, albo et nigro), communicatio (nexus), plenus screnus, screnus vigilans servatus (ubi navigatrum permittit).
- Ephemeris exercitationis: textus liber, ut `.txt` deponendus et ex fasciculo rursus onerandus („Încarcă (.txt)“, cum confirmatione si textum exstantem substituit), cum bulla ad diem et horam in notam inserendos et cum confirmatione ante deletionem. Per defaltam nihil in navigatro servatur; retentio localis optio est quam ipse signas.
- Autoaestimatio cum 10 quaestionibus et explicationibus; ordo responsorum in quovis conatu permiscetur; in fine indicia apparent ad sectiones relegendas pro responsis erroneis.
- `prefers-reduced-motion` observat; ab latitudine 390 px operatur; sine JavaScript omnes sectiones ostenduntur.

## Instructio usus

1. Aperi paginam et sectionem ex menu sinistro elige (in telephono mobili preme ☰).
2. Terminum in campo quaestionis quaere; preme Enter vel eventum elige.
3. Exercitia notata „Exercițiu practic“ (Exercitium practicum) exercitia attentionis et visualisationis sunt, non processus therapeutici.
4. In „Jurnal“ (Ephemeris) notas scribe easque (`.txt`) depone antequam paginam claudis: per defaltam nihil usquam servatur; optione „Păstrează jurnalul în acest browser“ (Ephemeridem in hoc navigatro servare) signare potes.
5. In „Autoevaluare“ (Autoaestimatio) quaestionibus responde; „Reia testul“ (Probationem repete) responsa iterum permiscet.

## Secretum et rete

- Repositorium locale: per defaltam applicatio nihil in `localStorage`, `sessionStorage`, IndexedDB aut crustulis scribit, et ephemeris solum in memoria paginae exstat. Solum si ipse „Păstrează jurnalul în acest browser“ signas, textus (non cryptatus) et index in `localStorage` servantur (claves `bioenergoterapie.jurnal.*`); signum removere eos delet.
- Rete: applicatio nullas petitiones retis facit nullosque nexus externos continet; CSP (`default-src 'none'`, scriptum per hash SHA-256 auctoratum, sine `'unsafe-inline'` pro scriptis) omnem onerationem externam prohibet. In `<head>` solum inscriptiones in metadatis Open Graph apparent (`chiuta.github.io`), ad quas applicatio non accedit.
- Permissiones: nullas permissiones petit. „Ecran activ“ (Screen Wake Lock) et „Distribuie“ (Communicare; menu communicationis vel tabula exscriptorum) solum operantur cum bullas premis.
- Nulla telemetria, nulli rationes.

## Fines et monita

- Materia medica non est neque diagnosim aut curationem substituit. Ad quodlibet signum perdurans medicum adi; applicatio nullum processum contra morbos commendat.
- Campus energiae, aura, chakrae et „prana colorata“ scientifice demonstrata non sunt; investigationes moderatae de usibus affinibus (exempli gratia Therapeutic Touch) nullam efficaciam praeter placebo invenerunt. Mentio experimenti in JAMA anno 1998 editi ex memoria auctoris applicationis oritur et ante citationem verificanda est.
- Structura quinque graduum systema Pranic Healing sequitur neque sola possibilis ordinatio campi est.
- Assertiones de statu therapiae bioenergeticae in Romania et de „therapia bioenergetica Europae Mediae“ non verificatae notantur.
- Usus „distantes“ ut praemissa practicantium exhibentur, sine argumento effectus.

## Operatio localis / sine rete

Deponas `index.html` et in navigatro aperias; interrete non eget. Pro GitHub Pages repositorium publica (fasciculus `.nojekyll` inclusus est).

## Tabula argumentorum: fontes (2026-10-27)

Tabula „Quid argumenta dicant“ globum **Fontium** in omnibus 8 linguis accipit: Rosa et al., *JAMA* 1998;279(13):1005-1010 (Therapeutic Touch); O'Mathúna, *Cochrane Database Syst Rev*, CD002766 (**retractum**, vide infra); Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Pro Pranic Healing / bioenergoterapia ut systemate nulla recensio systematica dedicata inventa est: notatum „fons complendus“. Nulla assertio therapeutica.

### Fontium verificatio (2026-10-27, 2.0.2)

- **Rosa et al., JAMA 1998;279(13):1005-1010**: citatio in pagina JAMA Network confirmata (jamanetwork.com/journals/jama/fullarticle/187390).
- **O'Mathúna, recensio Cochrane CD002766: RETRACTA.** Pagina Cochrane Library versionis pub6 (DOI 10.1002/14651858.CD002766.pub6) declarat: „This review has been withdrawn due to serious concerns over the validity of included studies“ (nuntius die 23/08/16 datus). Textus prior eam citabat ut „2016;(5)“ et conclusionem eius summatim referebat; utrumque remotum est: globus Fontium nunc dicit recensionem retractam esse, et summarium eam non iam ut argumentum invocat. Versiones priores recensionis (exempli gratia pub4, quaestiones usque ad Ianuarium 2014) exstant, sed ne illae quidem citantur.
- **Jain & Mills, Int J Behav Med 2010**: titulus et DOI 10.1007/s12529-009-9062-4 confirmati (tabula eScholarship); volumen, fasciculus et paginae 17(1):1-16 in paginis, quas aperire potui, NON visibilia erant, itaque ab auctore denuo confirmanda manent.
- Pranic Healing ut systema: adhuc „fons complendus“.

## Historia / Tabula mutationum

### 1.3.4 — 2026-10-22
- fff-kit 1.1.4: areae tactus et magnitudo textus minima; areae tactus/textus correctae

### 1.3.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterationes, defensio contra clickjacking

### 1.3.2 — 2026-10-22
- Fenestrae indigenae confirm()/prompt() navigatri substitutae sunt fenestris propriis in 8 linguas versis (deletio ephemeridis, substitutio in onerando fasciculo, exscriptio nexus manualis).

### 1.2.0 — 2026-10-19
- In legenda diagrammatis, nexus ♪ (nova tabula) pro quovis ex 7 centris ad Aurora (`#<chakra>`; sonum non incipit), cum monito: frequentiae in Aurora conventio moderna sunt, ad Pranic Healing non pertinent neque effectum therapeuticum demonstratum habent.

### 1.1.0 — 2026-10-14
- Copia subsidiaria et notatio datorum (fff-kit).

### 1.0.0 — 12 Octobris 2026
- Versio et dies postremae renovationis in applicatione ostenduntur (pes paginae).

### 11.10.2026 (tertia renovatio) — 11 Octobris 2026
- Ephemeris: optio „Păstrează jurnalul în acest browser“ (per defaltam inactiva, cum monito repositorium non cryptari; signum removere exemplar servatum delet). Nullum novum contentum de usibus aut de valetudine.

### 11.10.2026 (secunda renovatio) — 11 Octobris 2026
- Securitas: CSP cum `script-src` per hash SHA-256, sine `'unsafe-inline'` pro scriptis.
- Ephemeris: onerare rursus ex fasciculo `.txt` et diem horamque inserere (ephemeris solum in memoria paginae manet).
- Autoaestimatio: indicia ad sectiones relegendas pro quaestionibus erroneis (nullum novum contentum).

### 11.10.2026 — 11 Octobris 2026
- Accessibilitas: titulus h1 in area principali (is qui in menu laterali erat in telephono mobili celabatur); probatio axe sine violationibus ad 1280 et 360 px.
- Ephemeris in sola memoria manet, consulto (secretum); monitum in discessu a pagina et depositio `.txt`.

## Licentia

MIT — vide fasciculum LICENSE.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, nexus: alexio@trom.tf

## Summarium Latine

Bioenergoterapie est cursus in uno fasciculo, sine rete, Romanice scriptus de „therapia bioenergetica“ ut a practicantibus describitur, circa gradus Pranic Healing structus, cum historia, comparationibus, glossario, ephemeride exercitationis et quiz 10 quaestionum. Monitum perpetuum declarat usum medicinam non esse neque argumentum scientificum sanationis habere; campi energiae, aurae et chakrae scientifice demonstrata non sunt. Applicatio nullas petitiones retis facit, nullo repositorio navigatri utitur et nullas permissiones petit. Assertiones historicae et locales non verificatae in textu notantur.
