# Bioenergoterapie — interaktiv kurs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.1.3 · **Soñki yañartma:** 2026-11-22

**Allı:** sabit; tasvir etici tedqiqat (terapevtik iddialar yoq) · **Oflayn:** tam (tarmaq soraları yoq)

Interfeys tillerı: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Biyoenerji terapiyası ve Pranic Healing sistemi aqqında, bir, oflayn HTML faylı olaraq taşkil etilgen talim kursu. İnançqa dayanğan bir amaliyat; şifa berdigine dair ilmiy delil yoqtır.

**Canlı ilova:** https://chiuta.github.io/Bioenergoterapie/

![Screenshot](screenshot.en.png)

> **İhtar.** Biyoenerji terapiyası tıp degildir ve hastalıqlarnı davalamaz. Enerji saası, aura ve çakralar ruhiy an'anelerden kelgen añlayışlardır ve ilmiy cihetten isbatlanmağan; biyoenerji terapiyasınıñ er hangi bir hastalıqnı şifalağanına dair delil yoqtır. Doktor tarafından tayin etilgen davalanuvnı keciktirmeñiz yaki yarıda qaldırmañız. İhtar ilovanıñ er sayfasınıñ añ üstünde daimiy olaraq kösterile.

## Bu nedir

Biyoenerji terapiyası aqqında, amaliyatçılar onı nasıl tarif etse, şu şekilde, rumın tilinde bir öğrenüv ilovası: "insan enerji saası", tarihiy devirler (Therapeutic Touch, Pranic Healing, qigong ve prana an'aneleri), pedagogik çerçeve olaraq Pranic Healing sisteminiñ beş seviyesi, an'aneler arasında qıyaslamalar, bir lugat. Mündericede amaliyatçılarnıñ iddia etkenleri bayan etile ve davalanuv tevsiye etilmey. Men tasdiqlay almağan tarihiy teferruatlar ve Romaniyağa ait teferruatlar "[neverificat]" (tasdiqlanmağan) dep işaretlengen.

## İmkânlar

Kodda ve brauzerde teşkerildi:
- 13 bölük (yan menü, mobilde ☰): Kiriş, Tarih, Enerji saası (çakra ekseniniñ SVG şeması ile), temrinler ile beş talim seviyesi, Amaliy qullanuvlar, Beynelhalq mektepler, Lugat, Jurnal, Öz-bahalama.
- Kurs içinde izlev, diakritik işaretlerge ehemiyet bermey.
- Bölüklerge doğrudan bağlantılar (meselâ `#camp`); brauzerniñ "keri" tüymesi bölükler arasında işley.
- Basma (yalıñız kösterilgen bölük, qara-aq), paylaşuv (bağlantı), tam ekran, ekranı açıq tutuv (brauzer izin berse).
- Amaliyat jurnalı: serbest metin, `.txt` olaraq yüklenip ve fayldan keri yüklenip ola ("Încarcă (.txt)", mevcut metin deñişeceksa tasdiq ile), nota tarih ve saat ilâve etüv içün tüyme ve silgende tasdiq. Berqarar olaraq brauzerde hiç bir şey saqlanmay; yerli saqlav, özüñiz işaretlegen bir tercihtir.
- 10 sualli ve añlatmalı öz-bahalama; cevaplarnıñ tertibi er denemede qarıştırıla; soñunda yañlış cevaplar içün qaytadan oqulacaq bölüklerge işaretler çıqa.
- `prefers-reduced-motion` ayarına riayet eter; 390 px enden başlap işley; JavaScript olmadan bütün bölükler kösterile.

## Qullanıcı qılavuzı

1. Sayfanı açıñız ve soldaki menüden bir bölük saylañız (mobilde ☰ basıñız).
2. İzlev sahasında bir termin izleñiz; Enter basıñız yaki bir netice saylañız.
3. "Exercițiu practic" (Amaliy temrin) dep işaretlengen temrinler diqqat ve tasavvur temrinleridir, terapevtik areketler degil.
4. "Jurnal" (Jurnal) bölüginde notalar yazıñız ve sayfanı yapmazdan evel olarnı yükleñiz (`.txt`): berqarar olaraq hiç bir yerge saqlanmay; istege köre "Păstrează jurnalul în acest browser" (Jurnalnı bu brauzerde saqla) tercihini işaretley bilesiñiz.
5. "Autoevaluare" (Öz-bahalama) bölüginde sualler cevaplañız; "Reia testul" (Testni qaytadan başla) cevaplarnı yañıdan qarıştıra.

## Mahremiyet ve tarmaq

- Yerli saqlav: berqarar olaraq ilova `localStorage`, `sessionStorage`, IndexedDB yaki cookie fayllarğa hiç bir şey yazmay ve jurnal yalıñız sayfanıñ hafızasında ola. Yalıñız siz "Păstrează jurnalul în acest browser" tercihini işaretlegen halda (şifrelenmegen) metin ve bir köstergiç `localStorage` içinde saqlana (`bioenergoterapie.jurnal.*` açqıçları); işaretni almaq olarnı sile.
- Tarmaq: ilova hiç bir tarmaq sorası yapmay ve haricî bağlantılar saqlamay; bir CSP (`default-src 'none'`, skript SHA-256 hash ile vekâlet berilgen, skriptler içün `'unsafe-inline'` yoq) er türlü haricî yüklemelerni toqtata. `<head>` içinde yalıñız Open Graph meta-malümatında adresler bar (`chiuta.github.io`); ilova olarğa qarışmay.
- İzinler: hiç bir izin istemey. "Ecran activ" (Screen Wake Lock) ve "Distribuie" (Paylaş; paylaşuv menyusı yaki panoğa) yalıñız tüymelerge basqanıñızda işley.
- Sıfır telemetriya, hesaplar yoq.

## Sıñırlar ve ihtarlar

- Tıbbiy material degildir ve teşhis yaki davalanuvnıñ yerini almay. Devam etken er bir alâmet içün doktorğa barıñız; ilova hastalıqlar içün hiç bir areketni tevsiye etmey.
- Enerji saası, aura, çakralar ve "renkli prana" ilmiy cihetten isbatlanmağan; alâqalı amaliyatlar (meselâ Therapeutic Touch) üzerine kontrollı tedqiqatlar placebodan ziyade tesir tapmağan. 1998 senesi JAMA'da neşir etilgen bir tecribeniñ zikri ilova müellifiniñ hafızasından kele ve sitata etilmezden evel tasdiqlanmalı.
- Beş seviyeli yapı Pranic Healing sistemini taqip eter ve saanıñ yegâne mümkün teşkilâtı degildir.
- Biyoenerji terapiyasınıñ Romaniyadaki allı ve "Merkeziy Avropa biyoenerji terapiyası" aqqındaki iddialar tasdiqlanmağan dep işaretlengen.
- "Uzaqtan" amaliyatlar, tesir delili olmadan, amaliyatçılarnıñ farazı olaraq kösterile.

## Yerli / oflayn çalıştırma

`index.html` faylını yükleñiz ve brauzerde açıñız; internet kerekmey. GitHub Pages içün repozitoriyni neşir etiñiz (`.nojekyll` faylı kirsetilgen).

## Delil paneli: menbalar (2026-10-27)

"Delil ne deydir" paneline 8 tilniñ episinde bir **Menbalar** bloğı ilâve etile: Rosa et al., *JAMA* 1998;279(13):1005-1010 (Therapeutic Touch); O'Mathúna, *Cochrane Database Syst Rev*, CD002766 (**keri alınğan**, aşağığa baqıñız); Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Sistem olaraq Pranic Healing / biyoenerji terapiyası içün oña mahsus sistematik bir tedqiqat tapılmadı: "menba tamamlanacaq" dep işaretlendi. Terapevtik iddia yoq.

### Menba teşkerüvi (2026-10-27, 2.0.2)

- **Rosa et al., JAMA 1998;279(13):1005-1010**: sitata JAMA Network sayfasında tasdiqlandı (jamanetwork.com/journals/jama/fullarticle/187390).
- **O'Mathúna, Cochrane tedqiqatı CD002766: KERİ ALINĞAN.** pub6 versiyasınıñ (DOI 10.1002/14651858.CD002766.pub6) Cochrane Library sayfasında şöyle deyilir: "This review has been withdrawn due to serious concerns over the validity of included studies" (haberleme tarihi 23/08/16). Evelki metin onı "2016;(5)" dep zikir ete ve neticesini hulâsa ete edi; ekisi de çıqarıldı: Menbalar bloğı endi tedqiqatnıñ keri alınğanını bildire ve hulâsa onı artıq delil olaraq zikir etmey. Tedqiqatnıñ evelki versiyaları (meselâ 2014 yılı yanvarğa qadar izlevlerni ihtiva etken pub4) bar, lâkin olar da sitata etilmey.
- **Jain & Mills, Int J Behav Med 2010**: serlevha ve DOI 10.1007/s12529-009-9062-4 tasdiqlandı (eScholarship yazısı); cilt, sayı ve sayfalar 17(1):1-16 men açqan sayfalarda KÖRÜNMEDİ, onıñ içün müellif tarafından yañıdan tasdiqlanmalı.
- Sistem olaraq Pranic Healing: aman daa "menba tamamlanacaq".

## Tarih / Deñişiklikler jurnalı

### 1.3.4 — 2026-10-22
- fff-kit 1.1.4: tutunuv nuqtaları ve asgariy metin ölçüsi; tutunuv nuqtaları/metin tüzetildi

### 1.3.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 tekrar, clickjacking'ge qarşı qorçalav

### 1.3.2 — 2026-10-22
- Brauzerniñ yerli confirm()/prompt() qutuları 8 tilge tercime etilgen öz diyalog pencereleri ile deñiştirildi (jurnalnı silüv, fayl yüklegende deñiştirüv, bağlantıni qolnen kopiyalav).

### 1.2.0 — 2026-10-19
- Şema añlatmasında 7 merkezniñ er biri içün Aurora'ğa (`#<chakra>`; sesni başlatmay) ♪ bağlantısı (yañı sekme) ve şu ihtar ilâve etildi: Aurora'daki frekanslar zemaneviy bir kelişüvdir, Pranic Healing'niñ bir qısmı degildir ve isbatlanğan terapevtik tesiri yoqtır.

### 1.1.0 — 2026-10-14
- Zapas nusqa ve malümatlarnı işaretlev (fff-kit).

### 1.0.0 — 12 oktyabr 2026
- Versiya ve soñki yañartma tarihı ilovada kösterile (alt malümat).

### 11.10.2026 (üçünci yañartma) — 11 oktyabr 2026
- Jurnal: "Păstrează jurnalul în acest browser" tercihi (berqarar olaraq qapalı, saqlavnıñ şifrelenmegenligi aqqında ihtar ile; işaretni almaq saqlanğan nusqanı sile). Amaliyatlar yaki saylıq aqqında yañı münderice yoq.

### 11.10.2026 (ekinci yañartma) — 11 oktyabr 2026
- Emniyet: skriptler içün SHA-256 hash ile `script-src` CSP, skriptler içün `'unsafe-inline'` yoq.
- Jurnal: `.txt` faylından keri yüklev ve tarih ile saat ilâve etüv (jurnal yalıñız sayfanıñ hafızasında qala).
- Öz-bahalama: yañlış suallerge qaytadan oqulacaq bölüklerge işaretler (yañı münderice yoq).

### 11.10.2026 — 11 oktyabr 2026
- Erişilebilirlik: asıl sahada h1 serlevha (yan menüdekisi mobilde gizlengen edi); 1280 ve 360 px'te qaidabuzmasız axe teşkerüvi.
- Jurnal qasten yalıñız hafızada qala (mahremiyet); sayfadan çıqqanda ihtar ve `.txt` yüklev.

## Lisenziya

MIT — LICENSE faylına baqıñız.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: alexio@trom.tf

## İngliz tilinde hulâsa

Bioenergoterapie, amaliyatçılar tarif etkeni kibi "biyoenerji terapiyası" aqqında, Pranic Healing seviyeleri etrafında qurulğan; tarih, qıyaslamalar, lugat, amaliyat jurnalı ve 10 sualli imtihan ihtiva etken, bir fayllı, oflayn, rumın tilinde bir kurstır. Daimiy bir ihtar amaliyatnıñ tıp olmağanını ve şifa berdigine dair ilmiy delil olmağanını bildire; enerji saaları, aura ve çakralar ilmiy cihetten isbatlanmağan. İlova tarmaq soraları yapmay, brauzer saqlavını qullanmay ve izin istemey. Tasdiqlanmağan tarihiy ve yerli iddialar metinde işaretlengen.
