# Bioenergoterapie — interaktivní kurz

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.1.3 · **Poslední aktualizace:** 22. listopadu 2026

**Stav:** stabilní; popisná studie (bez léčebných tvrzení) · **Offline:** úplně (žádné síťové požadavky)

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Vzdělávací kurz o bioenergetické terapii a systému Pranic Healing v jediném offline souboru HTML. Praxe založená na víře, bez vědeckých důkazů o léčivém účinku.

**Živá aplikace:** https://chiuta.github.io/Bioenergoterapie/

![Snímek obrazovky](screenshot.en.png)

> **Upozornění.** Bioenergetická terapie není medicína a neléčí nemoci. Energetické pole, aura a čakry jsou pojmy z duchovních tradic a nebyly vědecky prokázány; neexistují důkazy, že bioenergetická terapie léčí jakékoli onemocnění. Neodkládejte ani nepřerušujte léčbu předepsanou lékařem. Upozornění je trvale zobrazeno v horní části každé stránky aplikace.

## Co to je

Výuková aplikace v rumunštině o bioenergetické terapii tak, jak ji popisují praktikující: „lidské energetické pole“, historické milníky (Therapeutic Touch, Pranic Healing, tradice čchi-kungu a prány), pět úrovní systému Pranic Healing jako pedagogický rámec, srovnání mezi tradicemi, slovníček. Obsah popisuje, co praktikující tvrdí, a nedoporučuje žádnou léčbu. Historické údaje a údaje o Rumunsku, které jsem nemohl ověřit, jsou označeny „[neverificat]“ (neověřeno).

## Funkce

Ověřeno v kódu a v prohlížeči:
- 13 sekcí (boční nabídka, ☰ na mobilu): Úvod, Historie, Energetické pole (s diagramem osy čaker ve formátu SVG), pět úrovní výcviku s cvičeními, Praktické aplikace, Mezinárodní školy, Slovníček, Deník, Sebehodnocení.
- Vyhledávání v kurzu, nerozlišující diakritiku.
- Přímé odkazy na sekce (například `#camp`); tlačítko „zpět“ prohlížeče funguje mezi sekcemi.
- Tisk (pouze zobrazené sekce, černobíle), sdílení (odkaz), celá obrazovka, udržení obrazovky vzhůru (kde to prohlížeč umožňuje).
- Deník praxe: volný text, ke stažení jako `.txt` a znovu načtitelný ze souboru („Încarcă (.txt)“, s potvrzením, pokud nahrazuje existující text), s tlačítkem pro vložení data a času do poznámky a potvrzením při vymazání. Ve výchozím nastavení se v prohlížeči nic neukládá; místní uchování je volba, kterou zaškrtnete sami.
- Sebehodnocení s 10 otázkami a vysvětlivkami; pořadí odpovědí se při každém pokusu zamíchá; na konci se u chybných odpovědí objeví odkazy na sekce, které je třeba si znovu přečíst.
- Respektuje `prefers-reduced-motion`; funguje od šířky 390 px; bez JavaScriptu se zobrazí všechny sekce.

## Uživatelská příručka

1. Otevřete stránku a vyberte sekci z nabídky vlevo (na mobilu stiskněte ☰).
2. Vyhledejte pojem v poli vyhledávání; stiskněte Enter nebo vyberte výsledek.
3. Cvičení označená „Exercițiu practic“ (Praktické cvičení) jsou cvičení pozornosti a vizualizace, nikoli léčebné postupy.
4. V „Jurnal“ (Deník) pište poznámky a před zavřením stránky je stáhněte (`.txt`): ve výchozím nastavení se nikam neukládá nic; volitelně můžete zaškrtnout „Păstrează jurnalul în acest browser“ (Uchovat deník v tomto prohlížeči).
5. V „Autoevaluare“ (Sebehodnocení) odpovídejte na otázky; „Reia testul“ (Opakovat test) znovu zamíchá odpovědi.

## Soukromí a síť

- Místní úložiště: ve výchozím nastavení aplikace nezapisuje nic do `localStorage`, `sessionStorage`, IndexedDB ani cookies a deník existuje pouze v paměti stránky. Pouze pokud sami zaškrtnete „Păstrează jurnalul în acest browser“, uloží se (nešifrovaný) text a indikátor do `localStorage` (klíče `bioenergoterapie.jurnal.*`); zrušením zaškrtnutí se smažou.
- Síť: aplikace nevytváří žádné síťové požadavky a neobsahuje žádné externí odkazy; CSP (`default-src 'none'`, skript povolený hashem SHA-256, bez `'unsafe-inline'` pro skripty) blokuje jakékoli externí načítání. V `<head>` se objevují pouze adresy v metadatech Open Graph (`chiuta.github.io`), ke kterým aplikace nepřistupuje.
- Oprávnění: nežádá žádná oprávnění. „Ecran activ“ (Screen Wake Lock) a „Distribuie“ (Sdílet; nabídka sdílení nebo schránka) fungují pouze po stisknutí tlačítek.
- Žádná telemetrie, žádné účty.

## Omezení a upozornění

- Není to lékařský materiál a nenahrazuje diagnózu ani léčbu. Při jakémkoli přetrvávajícím příznaku navštivte lékaře; aplikace nedoporučuje žádný postup při nemocech.
- Energetické pole, aura, čakry a „barevná prána“ nebyly vědecky prokázány; kontrolovaný výzkum souvisejících praktik (například Therapeutic Touch) nenalezl účinnost nad rámec placeba. Zmínka o experimentu publikovaném v JAMA v roce 1998 pochází z paměti autora aplikace a před citací musí být ověřena.
- Struktura pěti úrovní vychází ze systému Pranic Healing a není jedinou možnou organizací oboru.
- Tvrzení o postavení bioenergetické terapie v Rumunsku a o „středoevropské bioenergetické terapii“ jsou označena jako neověřená.
- „Dálkové“ praktiky jsou prezentovány jako předpoklad praktikujících, bez důkazů o účinku.

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; nepotřebuje internet. Pro GitHub Pages publikujte repozitář (soubor `.nojekyll` je součástí).

## Panel důkazů: zdroje (2026-10-27)

Panel „Co říkají důkazy“ získává blok **Zdroje** ve všech 8 jazycích: Rosa et al., *JAMA* 1998;279(13):1005-1010 (Therapeutic Touch); O'Mathúna, *Cochrane Database Syst Rev*, CD002766 (**stažen**, viz níže); Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Pro Pranic Healing / bioenergoterapii jako systém nebyl nalezen žádný specializovaný systematický přehled: označeno jako „zdroj k doplnění“. Žádné léčebné tvrzení.

### Kontrola zdrojů (2026-10-27, 2.0.2)

- **Rosa et al., JAMA 1998;279(13):1005-1010**: citace potvrzena na stránce JAMA Network (jamanetwork.com/journals/jama/fullarticle/187390).
- **O'Mathúna, přehled Cochrane CD002766: STAŽEN.** Stránka Cochrane Library verze pub6 (DOI 10.1002/14651858.CD002766.pub6) uvádí: „This review has been withdrawn due to serious concerns over the validity of included studies“ (oznámení z 23/08/16). Dřívější text jej citoval jako „2016;(5)“ a shrnoval jeho závěr; obojí je odstraněno: blok Zdroje nyní uvádí, že přehled byl stažen, a shrnutí se již na něj jako na důkaz neodvolává. Dřívější verze přehledu existují (např. pub4, vyhledávání do ledna 2014), ale ani ty se necitují.
- **Jain & Mills, Int J Behav Med 2010**: název a DOI 10.1007/s12529-009-9062-4 potvrzeny (záznam eScholarship); ročník, číslo a stránky 17(1):1-16 NEBYLY viditelné na stránkách, které jsem mohl otevřít, takže zůstávají k opětovnému potvrzení autorem.
- Pranic Healing jako systém: stále „zdroj k doplnění“.

## Historie / Seznam změn

### 1.3.4 — 2026-10-22
- fff-kit 1.1.4: dotykové cíle a minimální velikost textu; opraveny dotykové cíle/text

### 1.3.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterací, ochrana proti clickjackingu

### 1.3.2 — 2026-10-22
- Nativní dialogová okna prohlížeče confirm()/prompt() nahrazena vlastními dialogy přeloženými do 8 jazyků (vymazání deníku, nahrazení při načtení souboru, ruční zkopírování odkazu).

### 1.2.0 — 2026-10-19
- V legendě diagramu odkaz ♪ (nová karta) pro každé ze 7 center na Aurora (`#<chakra>`; nespouští zvuk), s upozorněním: frekvence v Aurora jsou moderní konvence, nejsou součástí Pranic Healing a nemají prokázaný léčebný účinek.

### 1.1.0 — 2026-10-14
- Záloha a označování dat (fff-kit).

### 1.0.0 — 12. října 2026
- Verze a datum poslední aktualizace se zobrazují v aplikaci (zápatí).

### 11.10.2026 (třetí aktualizace) — 11. října 2026
- Deník: volba „Păstrează jurnalul în acest browser“ (ve výchozím nastavení vypnuto, s upozorněním, že úložiště není šifrované; zrušení zaškrtnutí smaže uloženou kopii). Žádný nový obsah o praktikách ani zdraví.

### 11.10.2026 (druhá aktualizace) — 11. října 2026
- Zabezpečení: CSP s `script-src` podle hashe SHA-256, bez `'unsafe-inline'` pro skripty.
- Deník: opětovné načtení ze souboru `.txt` a vložení data a času (deník zůstává pouze v paměti stránky).
- Sebehodnocení: odkazy na sekce k opětovnému přečtení u chybných otázek (žádný nový obsah).

### 11.10.2026 — 11. října 2026
- Přístupnost: nadpis h1 v hlavní oblasti (ten v boční nabídce byl na mobilu skrytý); kontrola axe bez porušení při 1280 a 360 px.
- Deník zůstává záměrně pouze v paměti (soukromí); upozornění při opouštění stránky a stažení `.txt`.

## Licence

MIT — viz soubor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Shrnutí v angličtině

Bioenergoterapie je jednosouborový offline kurz v rumunštině o „bioenergetické terapii“ tak, jak ji popisují praktikující, strukturovaný podle úrovní Pranic Healing, s historií, srovnáními, slovníčkem, deníkem praxe a kvízem o 10 otázkách. Trvalé upozornění uvádí, že praxe není medicína a nemá vědecké důkazy o léčivém účinku; energetická pole, aury a čakry nejsou vědecky prokázány. Aplikace nevytváří žádné síťové požadavky, nepoužívá úložiště prohlížeče a nežádá žádná oprávnění. Neověřená historická a místní tvrzení jsou v textu označena.
