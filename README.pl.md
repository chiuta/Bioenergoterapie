# Bioenergoterapie — interaktywny kurs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.1.3 · **Ostatnia aktualizacja:** 22 listopada 2026

**Status:** stabilna; badanie opisowe (bez twierdzeń terapeutycznych) · **Offline:** pełny (bez żądań sieciowych)

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kurs edukacyjny o bioenergoterapii i systemie Pranic Healing w jednym pliku HTML działającym offline. Praktyka oparta na wierze, bez naukowych dowodów na uzdrawianie.

**Aplikacja online:** https://chiuta.github.io/Bioenergoterapie/

![Zrzut ekranu](screenshot.en.png)

> **Ostrzeżenie.** Bioenergoterapia nie jest medycyną i nie leczy chorób. Pole energetyczne, aura i czakry to pojęcia z tradycji duchowych i nie zostały naukowo udowodnione; nie ma dowodów, że bioenergoterapia leczy jakiekolwiek schorzenie. Nie opóźniaj ani nie przerywaj leczenia przepisanego przez lekarza. Ostrzeżenie jest wyświetlane stale u góry każdej strony aplikacji.

## Czym jest

Aplikacja edukacyjna w języku rumuńskim o bioenergoterapii w ujęciu praktykujących: „ludzkie pole energetyczne”, kamienie milowe historii (Therapeutic Touch, Pranic Healing, tradycje qigong i prany), pięć poziomów systemu Pranic Healing jako ramy pedagogiczne, porównania między tradycjami, słowniczek. Treść opisuje to, co twierdzą praktykujący, i nie zaleca żadnych terapii. Szczegóły historyczne oraz dotyczące Rumunii, których nie mogłem zweryfikować, są oznaczone „[neverificat]” (niezweryfikowane).

## Funkcje

Sprawdzone w kodzie i w przeglądarce:
- 13 sekcji (menu boczne, ☰ na urządzeniach mobilnych): Wprowadzenie, Historia, Pole energetyczne (z diagramem SVG osi czakr), pięć poziomów szkolenia z ćwiczeniami, Zastosowania praktyczne, Szkoły międzynarodowe, Słowniczek, Dziennik, Samoocena.
- Wyszukiwanie w kursie, niewrażliwe na znaki diakrytyczne.
- Bezpośrednie linki do sekcji (na przykład `#camp`); przycisk „wstecz” przeglądarki działa między sekcjami.
- Drukowanie (tylko wyświetlana sekcja, czarno-białe), udostępnianie (link), pełny ekran, utrzymywanie włączonego ekranu (tam, gdzie przeglądarka na to pozwala).
- Dziennik praktyki: dowolny tekst, do pobrania jako `.txt` i ponownego wczytania z pliku („Încarcă (.txt)”, z potwierdzeniem, jeśli zastępuje istniejący tekst), z przyciskiem wstawiającym datę i godzinę do notatki oraz potwierdzeniem przy czyszczeniu. Domyślnie nic nie jest zapisywane w przeglądarce; lokalne przechowywanie to opcja, którą zaznaczasz samodzielnie.
- Samoocena z 10 pytaniami i wyjaśnieniami; kolejność odpowiedzi jest mieszana przy każdej próbie; na końcu pojawiają się odnośniki do sekcji, które warto przeczytać ponownie w przypadku błędnych odpowiedzi.
- Respektuje `prefers-reduced-motion`; działa od szerokości 390 px; bez JavaScriptu wyświetlane są wszystkie sekcje.

## Instrukcja użytkownika

1. Otwórz stronę i wybierz sekcję z menu po lewej (na urządzeniach mobilnych naciśnij ☰).
2. Wyszukaj termin w polu wyszukiwania; naciśnij Enter lub wybierz wynik.
3. Ćwiczenia oznaczone „Exercițiu practic” (Ćwiczenie praktyczne) to ćwiczenia uwagi i wizualizacji, a nie procedury terapeutyczne.
4. W „Jurnal” (Dziennik) pisz notatki i pobierz je (`.txt`) przed zamknięciem strony: domyślnie nic nie jest nigdzie zapisywane; opcjonalnie możesz zaznaczyć „Păstrează jurnalul în acest browser” (Zachowaj dziennik w tej przeglądarce).
5. W „Autoevaluare” (Samoocena) odpowiadaj na pytania; „Reia testul” (Powtórz test) ponownie miesza odpowiedzi.

## Prywatność i sieć

- Pamięć lokalna: domyślnie aplikacja nie zapisuje niczego w `localStorage`, `sessionStorage`, IndexedDB ani w plikach cookie, a dziennik istnieje tylko w pamięci strony. Dopiero jeśli sam zaznaczysz „Păstrează jurnalul în acest browser”, (niezaszyfrowany) tekst i wskaźnik są zapisywane w `localStorage` (klucze `bioenergoterapie.jurnal.*`); odznaczenie je usuwa.
- Sieć: aplikacja nie wysyła żadnych żądań sieciowych i nie zawiera zewnętrznych linków; CSP (`default-src 'none'`, skrypt autoryzowany skrótem SHA-256, bez `'unsafe-inline'` dla skryptów) blokuje każde zewnętrzne ładowanie. W `<head>` pojawiają się tylko adresy w metadanych Open Graph (`chiuta.github.io`), z których aplikacja nie korzysta.
- Uprawnienia: nie żąda żadnych uprawnień. „Ecran activ” (Screen Wake Lock) i „Distribuie” (Udostępnij; menu udostępniania lub schowek) działają tylko po naciśnięciu przycisków.
- Zero telemetrii, brak kont.

## Ograniczenia i ostrzeżenia

- Nie jest to materiał medyczny i nie zastępuje diagnozy ani leczenia. W razie jakiegokolwiek utrzymującego się objawu zgłoś się do lekarza; aplikacja nie zaleca żadnej procedury w chorobach.
- Pole energetyczne, aura, czakry i „kolorowa prana” nie zostały naukowo udowodnione; kontrolowane badania pokrewnych praktyk (na przykład Therapeutic Touch) nie wykazały skuteczności wykraczającej poza placebo. Wzmianka o eksperymencie opublikowanym w JAMA w 1998 roku pochodzi z pamięci autora aplikacji i musi zostać zweryfikowana przed zacytowaniem.
- Struktura pięciu poziomów wynika z systemu Pranic Healing i nie jest jedyną możliwą organizacją tej dziedziny.
- Twierdzenia o statusie bioenergoterapii w Rumunii i o „środkowoeuropejskiej bioenergoterapii” są oznaczone jako niezweryfikowane.
- Praktyki „na odległość” są przedstawione jako założenie praktykujących, bez dowodów na skuteczność.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; nie wymaga internetu. Dla GitHub Pages opublikuj repozytorium (plik `.nojekyll` jest dołączony).

## Panel dowodów: źródła (2026-10-27)

Panel „Co mówią dowody” otrzymuje blok **Źródła** we wszystkich 8 językach: Rosa et al., *JAMA* 1998;279(13):1005-1010 (Therapeutic Touch); O'Mathúna, *Cochrane Database Syst Rev*, CD002766 (**wycofany**, zob. niżej); Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Dla Pranic Healing / bioenergoterapii jako systemu nie znaleziono dedykowanego przeglądu systematycznego: oznaczono jako „źródło do uzupełnienia”. Brak twierdzeń terapeutycznych.

### Weryfikacja źródeł (2026-10-27, 2.0.2)

- **Rosa et al., JAMA 1998;279(13):1005-1010**: cytowanie potwierdzone na stronie JAMA Network (jamanetwork.com/journals/jama/fullarticle/187390).
- **O'Mathúna, przegląd Cochrane CD002766: WYCOFANY.** Strona Cochrane Library wersji pub6 (DOI 10.1002/14651858.CD002766.pub6) podaje: „This review has been withdrawn due to serious concerns over the validity of included studies” (zawiadomienie z 23/08/16). Wcześniejszy tekst cytował go jako „2016;(5)” i streszczał jego wniosek; oba elementy usunięto: blok Źródła mówi teraz, że przegląd został wycofany, a streszczenie nie powołuje się już na niego jako na dowód. Istnieją wcześniejsze wersje przeglądu (np. pub4, wyszukiwania do stycznia 2014), lecz one również nie są cytowane.
- **Jain & Mills, Int J Behav Med 2010**: tytuł i DOI 10.1007/s12529-009-9062-4 potwierdzone (rekord eScholarship); tomu, numeru i stron 17(1):1-16 NIE było widać na stronach, które mogłem otworzyć, więc autor musi je jeszcze potwierdzić.
- Pranic Healing jako system: nadal „źródło do uzupełnienia”.

## Historia / Dziennik zmian

### 1.3.4 — 2026-10-22
- fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu; poprawiono cele dotykowe/tekst

### 1.3.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem

### 1.3.2 — 2026-10-22
- Natywne okna przeglądarki confirm()/prompt() zastąpiono własnymi oknami dialogowymi przetłumaczonymi na 8 języków (czyszczenie dziennika, zastępowanie go przy wczytywaniu pliku, ręczne kopiowanie linku).

### 1.2.0 — 2026-10-19
- W legendzie diagramu link ♪ (nowa karta) dla każdego z 7 ośrodków do Aurora (`#<chakra>`; nie uruchamia dźwięku), z ostrzeżeniem: częstotliwości w Aurora są nowoczesną konwencją, nie należą do Pranic Healing i nie mają udowodnionego działania terapeutycznego.

### 1.1.0 — 2026-10-14
- Kopia zapasowa i oznaczanie danych (fff-kit).

### 1.0.0 — 12 października 2026
- Wersja i data ostatniej aktualizacji są wyświetlane w aplikacji (stopka).

### 11.10.2026 (trzecia aktualizacja) — 11 października 2026
- Dziennik: opcja „Păstrează jurnalul în acest browser” (domyślnie wyłączona, z ostrzeżeniem, że przechowywanie nie jest szyfrowane; odznaczenie usuwa zapisaną kopię). Brak nowych treści o praktykach czy zdrowiu.

### 11.10.2026 (druga aktualizacja) — 11 października 2026
- Bezpieczeństwo: CSP z `script-src` według skrótu SHA-256, bez `'unsafe-inline'` dla skryptów.
- Dziennik: ponowne wczytywanie z pliku `.txt` i wstawianie daty i godziny (dziennik pozostaje tylko w pamięci strony).
- Samoocena: odnośniki do sekcji do ponownego przeczytania dla błędnych pytań (bez nowych treści).

### 11.10.2026 — 11 października 2026
- Dostępność: nagłówek h1 w obszarze głównym (ten w menu bocznym był ukryty na urządzeniach mobilnych); kontrola axe bez naruszeń przy 1280 i 360 px.
- Dziennik pozostaje celowo tylko w pamięci (prywatność); ostrzeżenie przy opuszczaniu strony i pobieranie `.txt`.

## Licencja

MIT — zobacz plik LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Podsumowanie po angielsku

Bioenergoterapie to jednoplikowy kurs offline w języku rumuńskim o „bioenergoterapii” w ujęciu praktykujących, zbudowany wokół poziomów Pranic Healing, z historią, porównaniami, słowniczkiem, dziennikiem praktyki i quizem z 10 pytań. Stała uwaga stwierdza, że praktyka nie jest medycyną i nie ma naukowych dowodów na uzdrawianie; pola energetyczne, aury i czakry nie zostały naukowo udowodnione. Aplikacja nie wysyła żądań sieciowych, nie używa pamięci przeglądarki i nie żąda uprawnień. Niezweryfikowane twierdzenia historyczne i lokalne są oznaczone w tekście.
