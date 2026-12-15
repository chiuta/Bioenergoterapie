# Bioenergoterapie — etkileşimli kurs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.1.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı; betimleyici çalışma (terapötik iddia içermez) · **Çevrimdışı:** tam (ağ isteği yok)

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Biyoenerji terapisi ve Pranic Healing sistemi üzerine, tek ve çevrimdışı bir HTML dosyası olarak hazırlanmış eğitici bir kurs. İnanca dayalı bir uygulama; iyileştirdiğine dair bilimsel bir kanıt yoktur.

**Canlı uygulama:** https://chiuta.github.io/Bioenergoterapie/

![Screenshot](screenshot.en.png)

> **Uyarı.** Biyoenerji terapisi tıp değildir ve hastalıkları tedavi etmez. Enerji alanı, aura ve çakralar manevi geleneklerden gelen kavramlardır ve bilimsel olarak kanıtlanmamıştır; biyoenerji terapisinin herhangi bir rahatsızlığı iyileştirdiğine dair kanıt yoktur. Bir doktorun önerdiği tedaviyi geciktirmeyin veya yarıda bırakmayın. Uyarı, uygulamanın her sayfasının en üstünde kalıcı olarak görüntülenir.

## Nedir

Biyoenerji terapisi üzerine, uygulayıcıların onu anlattığı biçimiyle, Romence bir öğrenme uygulaması: "insan enerji alanı", tarihsel dönüm noktaları (Therapeutic Touch, Pranic Healing, qigong ve prana gelenekleri), pedagojik bir çerçeve olarak Pranic Healing sisteminin beş seviyesi, gelenekler arası karşılaştırmalar, bir sözlük. İçerik, uygulayıcıların iddia ettiklerini aktarır ve tedavi önermez. Doğrulayamadığım tarihsel ayrıntılar ve Romanya'ya ilişkin ayrıntılar "[neverificat]" (doğrulanmadı) olarak işaretlenmiştir.

## Özellikler

Kodda ve tarayıcıda kontrol edildi:
- 13 bölüm (yan menü, mobilde ☰): Giriş, Tarih, Enerji alanı (çakra ekseninin SVG şemasıyla), alıştırmalı beş eğitim seviyesi, Pratik uygulamalar, Uluslararası okullar, Sözlük, Günlük, Öz değerlendirme.
- Kurs içinde arama; aksanlı ve aksansız harfleri ayırt etmez.
- Bölümlere doğrudan bağlantılar (örneğin `#camp`); tarayıcının "geri" düğmesi bölümler arasında çalışır.
- Yazdırma (yalnızca görüntülenen bölüm, siyah-beyaz), paylaşma (bağlantı), tam ekran, ekranı açık tutma (tarayıcının izin verdiği yerde).
- Uygulama günlüğü: serbest metin, `.txt` olarak indirilebilir ve bir dosyadan yeniden yüklenebilir ("Încarcă (.txt)", mevcut metnin yerini alacaksa onayla), nota tarih ve saat eklemek için bir düğme ve silerken onay. Varsayılan olarak tarayıcıda hiçbir şey kaydedilmez; yerel saklama, kendinizin işaretlediği bir seçenektir.
- 10 soruluk ve açıklamalı öz değerlendirme; cevapların sırası her denemede karıştırılır; sonunda yanlış cevaplar için yeniden okunacak bölümlere işaretçiler görünür.
- `prefers-reduced-motion` ayarına uyar; 390 px genişlikten itibaren çalışır; JavaScript olmadan tüm bölümler görüntülenir.

## Kullanım kılavuzu

1. Sayfayı açın ve soldaki menüden bir bölüm seçin (mobilde ☰ düğmesine basın).
2. Arama alanında bir terim arayın; Enter'a basın veya bir sonuç seçin.
3. "Exercițiu practic" (Pratik alıştırma) olarak işaretlenen alıştırmalar dikkat ve zihinde canlandırma alıştırmalarıdır, terapötik işlemler değildir.
4. "Jurnal" (Günlük) bölümünde notlar yazın ve sayfayı kapatmadan önce indirin (`.txt`): varsayılan olarak hiçbir yere kaydedilmez; isteğe bağlı olarak "Păstrează jurnalul în acest browser" (Günlüğü bu tarayıcıda sakla) seçeneğini işaretleyebilirsiniz.
5. "Autoevaluare" (Öz değerlendirme) bölümünde soruları cevaplayın; "Reia testul" (Testi yeniden başlat) cevapları yeniden karıştırır.

## Gizlilik ve ağ

- Yerel depolama: varsayılan olarak uygulama `localStorage`, `sessionStorage`, IndexedDB veya çerezlere hiçbir şey yazmaz ve günlük yalnızca sayfanın belleğinde bulunur. Yalnızca siz "Păstrează jurnalul în acest browser" seçeneğini işaretlerseniz (şifrelenmemiş) metin ve bir gösterge `localStorage` içine kaydedilir (`bioenergoterapie.jurnal.*` anahtarları); işareti kaldırmak bunları siler.
- Ağ: uygulama hiçbir ağ isteği yapmaz ve harici bağlantı içermez; bir CSP (`default-src 'none'`, betik SHA-256 özetiyle yetkilendirilmiş, betikler için `'unsafe-inline'` yok) her türlü harici yüklemeyi engeller. `<head>` içinde yalnızca Open Graph üst verilerinde adresler bulunur (`chiuta.github.io`); bunlara uygulama erişmez.
- İzinler: hiçbir izin istemez. "Ecran activ" (Screen Wake Lock) ve "Distribuie" (Paylaş; paylaşım menüsü veya pano) yalnızca düğmelere bastığınızda çalışır.
- Sıfır telemetri, hesap yok.

## Sınırlar ve uyarılar

- Tıbbi bir materyal değildir ve teşhis ya da tedavinin yerini almaz. Süren herhangi bir belirti için bir doktora başvurun; uygulama hastalıklar için hiçbir işlem önermez.
- Enerji alanı, aura, çakralar ve "renkli prana" bilimsel olarak kanıtlanmamıştır; ilişkili uygulamalar (örneğin Therapeutic Touch) üzerine yapılan kontrollü araştırmalar plasebonun ötesinde bir etkinlik bulmamıştır. 1998'de JAMA'da yayımlanan bir deneyin anılması uygulama yazarının hafızasından gelir ve alıntılanmadan önce doğrulanmalıdır.
- Beş seviyeli yapı Pranic Healing sistemini izler ve alanın mümkün tek düzenlemesi değildir.
- Biyoenerji terapisinin Romanya'daki durumuna ve "Orta Avrupa biyoenerji terapisi"ne ilişkin iddialar doğrulanmamış olarak işaretlenmiştir.
- "Uzaktan" uygulamalar, etki kanıtı olmaksızın uygulayıcıların öncülü olarak sunulur.

## Yerel / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın; internete ihtiyaç duymaz. GitHub Pages için depoyu yayımlayın (`.nojekyll` dosyası dahildir).

## Kanıt paneli: kaynaklar (2026-10-27)

"Kanıtlar ne diyor" paneline 8 dilin hepsinde bir **Kaynaklar** bloğu eklenir: Rosa et al., *JAMA* 1998;279(13):1005-1010 (Therapeutic Touch); O'Mathúna, *Cochrane Database Syst Rev*, CD002766 (**geri çekildi**, aşağıya bakın); Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Bir sistem olarak Pranic Healing / biyoenerji terapisi için ona özel sistematik bir derleme bulunamadı: "kaynak tamamlanacak" olarak işaretlendi. Terapötik iddia yok.

### Kaynak kontrolü (2026-10-27, 2.0.2)

- **Rosa et al., JAMA 1998;279(13):1005-1010**: atıf JAMA Network sayfasında doğrulandı (jamanetwork.com/journals/jama/fullarticle/187390).
- **O'Mathúna, Cochrane derlemesi CD002766: GERİ ÇEKİLDİ.** pub6 sürümünün (DOI 10.1002/14651858.CD002766.pub6) Cochrane Library sayfasında şöyle denir: "This review has been withdrawn due to serious concerns over the validity of included studies" (bildirim tarihi 23/08/16). Önceki metin onu "2016;(5)" olarak anıyor ve sonucunu özetliyordu; ikisi de kaldırıldı: Kaynaklar bloğu artık derlemenin geri çekildiğini belirtiyor ve özet onu artık kanıt olarak anmıyor. Derlemenin önceki sürümleri (örneğin Ocak 2014'e kadar aramaları içeren pub4) mevcuttur, ancak onlar da alıntılanmaz.
- **Jain & Mills, Int J Behav Med 2010**: başlık ve DOI 10.1007/s12529-009-9062-4 doğrulandı (eScholarship kaydı); cilt, sayı ve sayfalar 17(1):1-16 açabildiğim sayfalarda GÖRÜNMEDİ, bu nedenle yazar tarafından yeniden doğrulanması gerekiyor.
- Bir sistem olarak Pranic Healing: hâlâ "kaynak tamamlanacak".

## Geçmiş / Değişiklik günlüğü

### 1.3.4 — 2026-10-22
- fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu; dokunma hedefleri/metin düzeltildi

### 1.3.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 yineleme, clickjacking karşıtı koruma

### 1.3.2 — 2026-10-22
- Tarayıcının yerel confirm()/prompt() kutuları, 8 dile çevrilmiş kendi iletişim kutularıyla değiştirildi (günlüğü temizleme, dosya yüklerken değiştirme, bağlantıyı elle kopyalama).

### 1.2.0 — 2026-10-19
- Şema açıklamasında, 7 merkezin her biri için Aurora'ya (`#<chakra>`; sesi başlatmaz) giden bir ♪ bağlantısı (yeni sekme) ve şu uyarı: Aurora'daki frekanslar modern bir kuraldır, Pranic Healing'in parçası değildir ve kanıtlanmış bir terapötik etkisi yoktur.

### 1.1.0 — 2026-10-14
- Yedekleme ve verilerin etiketlenmesi (fff-kit).

### 1.0.0 — 12 Ekim 2026
- Sürüm ve son güncelleme tarihi uygulamada gösterilir (alt bilgi).

### 11.10.2026 (üçüncü güncelleme) — 11 Ekim 2026
- Günlük: "Păstrează jurnalul în acest browser" seçeneği (varsayılan olarak kapalı; depolamanın şifrelenmediği uyarısıyla; işareti kaldırmak kaydedilen kopyayı siler). Uygulamalar veya sağlık hakkında yeni içerik yok.

### 11.10.2026 (ikinci güncelleme) — 11 Ekim 2026
- Güvenlik: `script-src` için SHA-256 özetli CSP, betikler için `'unsafe-inline'` yok.
- Günlük: bir `.txt` dosyasından yeniden yükleme ve tarih ile saat ekleme (günlük yalnızca sayfanın belleğinde kalır).
- Öz değerlendirme: yanlış sorular için yeniden okunacak bölümlere işaretçiler (yeni içerik yok).

### 11.10.2026 — 11 Ekim 2026
- Erişilebilirlik: ana alanda h1 başlığı (yan menüdeki mobilde gizliydi); 1280 ve 360 px'te ihlalsiz axe kontrolü.
- Günlük bilerek yalnızca bellekte kalır (gizlilik); sayfadan ayrılırken uyarı ve `.txt` indirme.

## Lisans

MIT — LICENSE dosyasına bakın.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

## İngilizce özet

Bioenergoterapie, uygulayıcıların anlattığı biçimiyle "biyoenerji terapisi" üzerine, Pranic Healing seviyeleri çevresinde yapılandırılmış; tarih, karşılaştırmalar, sözlük, uygulama günlüğü ve 10 soruluk bir sınav içeren, tek dosyalı, çevrimdışı, Romence bir kurstur. Kalıcı bir uyarı, uygulamanın tıp olmadığını ve iyileştirdiğine dair bilimsel bir kanıt bulunmadığını belirtir; enerji alanları, auralar ve çakralar bilimsel olarak kanıtlanmamıştır. Uygulama ağ isteği yapmaz, tarayıcı depolamasını kullanmaz ve izin istemez. Doğrulanmamış tarihsel ve yerel iddialar metinde işaretlenmiştir.
