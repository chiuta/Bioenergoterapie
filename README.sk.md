# Bioenergoterapie — interaktívny kurz

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.1.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná; opisná štúdia (bez terapeutických tvrdení) · **Offline:** úplne (bez sieťových požiadaviek)

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Vzdelávací kurz o bioenergetickej terapii a systéme Pranic Healing v jedinom offline súbore HTML. Prax založená na viere, bez vedeckých dôkazov o liečení.

**Aplikácia online:** https://chiuta.github.io/Bioenergoterapie/

![Screenshot](screenshot.en.png)

> **Upozornenie.** Bioenergetická terapia nie je medicína a nelieči choroby. Energetické pole, aura a čakry sú pojmy z duchovných tradícií a neboli vedecky preukázané; neexistuje dôkaz, že bioenergetická terapia lieči akékoľvek ochorenie. Neodkladajte ani neprerušujte liečbu predpísanú lekárom. Upozornenie je trvalo zobrazené v hornej časti každej stránky aplikácie.

## Čo to je

Učebná aplikácia v rumunčine o bioenergetickej terapii tak, ako ju opisujú praktici: „ľudské energetické pole", historické medzníky (Therapeutic Touch, Pranic Healing, tradície čchi-kungu a prány), päť úrovní systému Pranic Healing ako pedagogický rámec, porovnania medzi tradíciami, slovník pojmov. Obsah opisuje, čo tvrdia praktici, a neodporúča liečbu. Historické podrobnosti a podrobnosti o Rumunsku, ktoré som nemohol overiť, sú označené „[neverificat]" (neoverené).

## Funkcie

Skontrolované v kóde a v prehliadači:
- 13 sekcií (bočné menu, ☰ na mobile): Úvod, História, Energetické pole (so schémou osi čakier vo formáte SVG), päť úrovní výcviku s cvičeniami, Praktické aplikácie, Medzinárodné školy, Slovník pojmov, Denník, Sebahodnotenie.
- Vyhľadávanie v rámci kurzu, bez ohľadu na diakritiku.
- Priame odkazy na sekcie (napríklad `#camp`); tlačidlo prehliadača „späť" funguje medzi sekciami.
- Tlač (iba zobrazená sekcia, čiernobielo), zdieľanie (odkaz), celá obrazovka, ponechanie obrazovky zapnutej (ak to prehliadač umožňuje).
- Denník praxe: voľný text, možno ho stiahnuť ako `.txt` a znova načítať zo súboru („Încarcă (.txt)", s potvrdením, ak nahrádza existujúci text), s tlačidlom na vloženie dátumu a času do poznámky a potvrdením pri vymazaní. Predvolene sa v prehliadači nič neukladá; lokálne uchovávanie je voľba, ktorú si zaškrtnete sami.
- Sebahodnotenie s 10 otázkami a vysvetleniami; poradie odpovedí sa pri každom pokuse premieša; na konci sa zobrazia odkazy na sekcie, ktoré si treba znova prečítať pri nesprávnych odpovediach.
- Rešpektuje `prefers-reduced-motion`; funguje od šírky 390 px; bez JavaScriptu sa zobrazia všetky sekcie.

## Používateľská príručka

1. Otvorte stránku a vyberte sekciu z menu vľavo (na mobile stlačte ☰).
2. Vyhľadajte pojem v poli vyhľadávania; stlačte Enter alebo vyberte výsledok.
3. Cvičenia označené „Exercițiu practic" (Praktické cvičenie) sú cvičenia pozornosti a vizualizácie, nie terapeutické postupy.
4. V sekcii „Jurnal" (Denník) píšte poznámky a pred zatvorením stránky ich stiahnite (`.txt`): predvolene sa nikam nič neukladá; voliteľne môžete zaškrtnúť „Păstrează jurnalul în acest browser" (Uchovať denník v tomto prehliadači).
5. V sekcii „Autoevaluare" (Sebahodnotenie) odpovedajte na otázky; „Reia testul" (Zopakovať test) odpovede znova premieša.

## Súkromie a sieť

- Lokálne úložisko: aplikácia predvolene nič nezapisuje do `localStorage`, `sessionStorage`, IndexedDB ani cookies a denník existuje iba v pamäti stránky. Iba ak sami zaškrtnete „Păstrează jurnalul în acest browser", uloží sa (nezašifrovaný) text a indikátor do `localStorage` (kľúče `bioenergoterapie.jurnal.*`); zrušenie zaškrtnutia ich vymaže.
- Sieť: aplikácia nevykonáva žiadne sieťové požiadavky a neobsahuje externé odkazy; CSP (`default-src 'none'`, skript povolený hashom SHA-256, bez `'unsafe-inline'` pre skripty) blokuje akékoľvek externé načítanie. V `<head>` sa nachádzajú iba adresy v metaúdajoch Open Graph (`chiuta.github.io`), ku ktorým aplikácia nepristupuje.
- Povolenia: nežiada žiadne povolenia. „Ecran activ" (Screen Wake Lock) a „Distribuie" (Zdieľať; ponuka zdieľania alebo schránka) fungujú iba po stlačení tlačidiel.
- Nulová telemetria, žiadne účty.

## Obmedzenia a upozornenia

- Nejde o lekársky materiál a nenahrádza diagnózu ani liečbu. Pri akomkoľvek pretrvávajúcom príznaku navštívte lekára; aplikácia neodporúča žiadny postup pri chorobách.
- Energetické pole, aura, čakry a „farebná práná" neboli vedecky preukázané; kontrolovaný výskum príbuzných praktík (napríklad Therapeutic Touch) nezistil účinnosť nad rámec placeba. Zmienka o experimente publikovanom v JAMA v roku 1998 pochádza z pamäti autora aplikácie a pred citovaním ju treba overiť.
- Päťúrovňová štruktúra sleduje systém Pranic Healing a nie je jedinou možnou organizáciou oblasti.
- Tvrdenia o postavení bioenergetickej terapie v Rumunsku a o „stredoeurópskej bioenergetickej terapii" sú označené ako neoverené.
- „Diaľkové" praktiky sú uvedené ako predpoklad praktikov, bez dôkazu o účinku.

## Spustenie lokálne / offline

Stiahnite `index.html` a otvorte ho v prehliadači; nepotrebuje internet. Pre GitHub Pages zverejnite repozitár (súbor `.nojekyll` je súčasťou).

## Panel dôkazov: zdroje (2026-10-27)

Panel „Čo hovoria dôkazy" dostáva blok **Zdroje** vo všetkých 8 jazykoch: Rosa et al., *JAMA* 1998;279(13):1005-1010 (Therapeutic Touch); O'Mathúna, *Cochrane Database Syst Rev*, CD002766 (**stiahnutý**, pozri nižšie); Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Pre Pranic Healing / bioenergetickú terapiu ako systém sa nenašiel žiadny osobitný systematický prehľad: označené ako „zdroj treba doplniť". Žiadne terapeutické tvrdenie.

### Kontrola zdrojov (2026-10-27, 2.0.2)

- **Rosa et al., JAMA 1998;279(13):1005-1010**: citácia potvrdená na stránke JAMA Network (jamanetwork.com/journals/jama/fullarticle/187390).
- **O'Mathúna, prehľad Cochrane CD002766: STIAHNUTÝ.** Stránka Cochrane Library k verzii pub6 (DOI 10.1002/14651858.CD002766.pub6) uvádza: „This review has been withdrawn due to serious concerns over the validity of included studies" (oznámenie z 23/08/16). Predchádzajúci text ho citoval ako „2016;(5)" a zhrnul jeho záver; oboje je odstránené: blok Zdroje teraz uvádza, že prehľad bol stiahnutý, a zhrnutie sa naň už neodvoláva ako na dôkaz. Skoršie verzie prehľadu (napríklad pub4, vyhľadávania do januára 2014) existujú, ale ani tie sa necitujú.
- **Jain & Mills, Int J Behav Med 2010**: názov a DOI 10.1007/s12529-009-9062-4 potvrdené (záznam eScholarship); ročník, číslo a strany 17(1):1-16 NEBOLI viditeľné na stránkach, ktoré som mohol otvoriť, preto ich musí autor znova potvrdiť.
- Pranic Healing ako systém: stále „zdroj treba doplniť".

## História / Zoznam zmien

### 1.3.4 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu; dotykové plochy/text opravené

### 1.3.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu

### 1.3.2 — 2026-10-22
- Natívne okná prehliadača confirm()/prompt() nahradené vlastnými dialógmi preloženými do 8 jazykov (vymazanie denníka, nahradenie pri načítaní súboru, ručné kopírovanie odkazu).

### 1.2.0 — 2026-10-19
- V legende schémy odkaz ♪ (nová karta) pre každé zo 7 centier na Aurora (`#<chakra>`; nespúšťa zvuk), s upozornením: frekvencie v Aurora sú moderná konvencia, nie sú súčasťou Pranic Healing a nemajú preukázaný terapeutický účinok.

### 1.1.0 — 2026-10-14
- Záloha a označovanie údajov (fff-kit).

### 1.0.0 — 12. októbra 2026
- Verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii (päta).

### 11.10.2026 (tretia aktualizácia) — 11. októbra 2026
- Denník: voľba „Păstrează jurnalul în acest browser" (predvolene vypnutá, s upozornením, že úložisko nie je šifrované; zrušenie zaškrtnutia vymaže uloženú kópiu). Žiadny nový obsah o praktikách alebo zdraví.

### 11.10.2026 (druhá aktualizácia) — 11. októbra 2026
- Bezpečnosť: CSP so `script-src` podľa hashu SHA-256, bez `'unsafe-inline'` pre skripty.
- Denník: opätovné načítanie zo súboru `.txt` a vloženie dátumu a času (denník zostáva iba v pamäti stránky).
- Sebahodnotenie: odkazy na sekcie na opätovné prečítanie pri nesprávnych otázkach (bez nového obsahu).

### 11.10.2026 — 11. októbra 2026
- Prístupnosť: nadpis h1 v hlavnej oblasti (ten v bočnom menu bol na mobile skrytý); kontrola axe bez porušení pri 1280 a 360 px.
- Denník zostáva zámerne iba v pamäti (súkromie); upozornenie pri opustení stránky a stiahnutie `.txt`.

## Licencia

MIT — pozri súbor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Zhrnutie v angličtine

Bioenergoterapie je jednosúborový, offline kurz v rumunčine o „bioenergetickej terapii" tak, ako ju opisujú praktici, štruktúrovaný okolo úrovní Pranic Healing, s históriou, porovnaniami, slovníkom pojmov, denníkom praxe a kvízom s 10 otázkami. Trvalé upozornenie uvádza, že prax nie je medicína a nemá vedecké dôkazy o liečení; energetické polia, aury a čakry neboli vedecky preukázané. Aplikácia nevykonáva sieťové požiadavky, nepoužíva úložisko prehliadača a nežiada povolenia. Neoverené historické a miestne tvrdenia sú v texte označené.
