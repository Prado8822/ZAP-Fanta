# Projekt systemu informatycznego — internetowa wypożyczalnia filmów z dostępem na 72 godziny

**Dokumentacja projektowa** · v0.5 opublikowana · v0.9 w przygotowaniu

**Zespół wykonawczy** — Fanta · **Grupa** — do ustalenia · **Repozytorium** — [Prado8822/ZAP-Fanta](https://github.com/Prado8822/ZAP-Fanta)

**Zamawiający** — niewielki, fikcyjny operator VOD reprezentowany przez prowadzącego zajęcia.

**Przedmiot** — Zaawansowany projekt zespołowy cz. 1

| Rola | Imię i nazwisko |
|---|---|
| Project Manager i analityk biznesowy | Ivan Karabut |
| Architekt systemu, projektant danych i bezpieczeństwa | Nazar Honcharuk |
| Przygotowanie dokumentacji i wzajemne recenzje | Ivan Karabut i Nazar Honcharuk |

<!--
Ten plik służy dwóm celom:
1) na GitHubie — strona tytułowa, historia zmian i spis treści z linkami do rozdziałów,
2) w VS Code z rozszerzeniem "Markdown Preview Enhanced" (MPE) — scalenie wszystkich rozdziałów do jednego PDF.
   Dyrektywy @import na końcu pliku działają TYLKO w MPE; na GitHubie wyświetlą się jako zwykły tekst — to zamierzone.
   Eksport: podgląd MPE → prawy przycisk → Export → Chrome (Puppeteer) → PDF. Szczegóły: G03, rozdz. 7.
PDF NIE jest commitowany (.gitignore) — dołączamy go do GitHub Release v1.0.
-->

## Historia zmian

| Wersja | Stan wydania | Autorzy | Zakres | Recenzja |
|---|---|---|---|---|
| v0.9 | W przygotowaniu | Ivan Karabut i Nazar Honcharuk | C4-01–02, ERD-01, słownik danych, RI-01–06, ST-01, SEQ-01–03, cztery kontrakty API, model logowania, uzgadnianie płatności i propozycje ADR-001–004. | [Architektura](https://github.com/Prado8822/ZAP-Fanta/pull/31) i [szkic danych oraz API](https://github.com/Prado8822/ZAP-Fanta/pull/33) po recenzji. [Słownik i ADR-002](https://github.com/Prado8822/ZAP-Fanta/pull/35) oraz [stany i sekwencje](https://github.com/Prado8822/ZAP-Fanta/pull/37) po recenzji. [Logowanie](https://github.com/Prado8822/ZAP-Fanta/pull/39) po recenzji. ADR-004 i zmiany w SEQ-01 oraz API-11 do przeglądu. |
| [v0.5](https://github.com/Prado8822/ZAP-Fanta/releases/tag/v0.5) | Opublikowano 31.12.2026 | Ivan Karabut i Nazar Honcharuk | Karta projektu, trzy procesy, 15 historii, 38 scenariuszy, 8 wymagań jakościowych i ich powiązania w rozdziale 6. | Obaj autorzy recenzowali wzajemnie zmiany w rozdziałach 1 i 2. Obaj przeczytali rozdziały 1 i 2 w całości. |
| [v0.1](https://github.com/Prado8822/ZAP-Fanta/releases/tag/v0.1) | Opublikowano 29.12.2026 | Ivan Karabut i Nazar Honcharuk | Skład zespołu, wstępna karta projektu, granice MVP, pierwsze pięć historii Must Have i 10 scenariuszy powiązanych z modułami. | Nazar Honcharuk zatwierdził [kartę projektu](https://github.com/Prado8822/ZAP-Fanta/pull/8), a Ivan Karabut [pierwsze wymagania](https://github.com/Prado8822/ZAP-Fanta/pull/10). |

[Szczegółowa historia wersji](../CHANGELOG.md) · [Zakres bieżących prac](../README.md)

Wydanie v0.5 obejmuje wymagania i sposoby ich sprawdzenia. W ramach v0.9 rozwijamy rozdziały 3–5. Styl architektury, model danych, logowanie i sposób potwierdzania płatności wymagają uzgodnienia. Do uzupełnienia pozostają m.in. szczegółowa macierz uprawnień API i sekcje 5.2–5.4.

## Spis treści

1. [Karta Projektu i Uzasadnienie Biznesowe](01_karta_projektu.md)
   - [Mierniki](01_karta_projektu.md#cel-01) · [Interesariusze](01_karta_projektu.md#int-01) · [Zakres](01_karta_projektu.md#mod-01) · [Słownik](01_karta_projektu.md#slownik) · [RACI](01_karta_projektu.md#raci)
2. [Specyfikacja Wymagań Systemowych](02_wymagania.md)
   - [Aktorzy](02_wymagania.md#act-01) · [Zamówienie i płatność](02_wymagania.md#proc-01) · [Uruchomienie i zakończenie seansu](02_wymagania.md#proc-02) · [Publikacja oferty](02_wymagania.md#proc-03)
   - [Reguły](02_wymagania.md#rb-01) · [Historie i kryteria akceptacji](02_wymagania.md#zestawienie) · [Wymagania jakościowe](02_wymagania.md#jakosc)
3. [Architektura Systemu i Decyzje Technologiczne](03_architektura.md)
   - [Kontekst C4-01](03_architektura.md#c4-01) · [Kontenery C4-02](03_architektura.md#c4-02) · [Propozycja ADR-001](adr/ADR-001-styl-architektury.md) · [Propozycja ADR-002](adr/ADR-002-model-danych.md) · [Propozycja ADR-003](adr/ADR-003-logowanie.md) · [Propozycja ADR-004](adr/ADR-004-platnosci.md)
4. [Szczegółowy Projekt Danych i Logiki](04_dane_i_logika.md)
   - [ERD-01](04_dane_i_logika.md#erd-01) · [Słownik danych](04_dane_i_logika.md#slownik-danych) · [Reguły integralności](04_dane_i_logika.md#reguly-integralnosci) · [ST-01](04_dane_i_logika.md#st-01) · [SEQ-01](04_dane_i_logika.md#seq-01) · [SEQ-02](04_dane_i_logika.md#seq-02) · [SEQ-03](04_dane_i_logika.md#seq-03) · [API zamówień](04_dane_i_logika.md#api-03) · [Wynik płatności](04_dane_i_logika.md#api-11)
5. [Bezpieczeństwo, Infrastruktura i Eksploatacja](05_bezpieczenstwo_eksploatacja.md)
   - [Sesja logowania](05_bezpieczenstwo_eksploatacja.md#sesja-logowania) · [Próby kontrolne](05_bezpieczenstwo_eksploatacja.md#kontrola-logowania)
6. [Matryca Śledzenia Wymagań (Traceability Matrix)](06_macierz_sledzenia.md)
   - [Cele biznesowe](06_macierz_sledzenia.md#cele-biznesowe) · [Wymagania funkcjonalne](06_macierz_sledzenia.md#wiersz-fr-01) · [Wymagania jakościowe](06_macierz_sledzenia.md#powiazania-nfr) · [Powiązania RI](06_macierz_sledzenia.md#powiazania-ri) · [Powiązania ADR-003](06_macierz_sledzenia.md#adr-003) · [Kontrola płatności](06_macierz_sledzenia.md#kontrola-platnosci) · [Kontrola pokrycia](06_macierz_sledzenia.md#pokrycie)

[Rejestr decyzji architektonicznych (ADR)](adr/README.md) · [Załącznik C. Makiety](zalaczniki/README.md) · [UI-01. Oferta i cena](zalaczniki/ui-01-oferta.svg) · [UI-02. Moje wypożyczenia](zalaczniki/ui-02-wypozyczenia.svg)

<div style="page-break-after: always;"></div>

<!-- ===== Scalenie rozdziałów do PDF (Markdown Preview Enhanced) ===== -->

@import "01_karta_projektu.md"

<div style="page-break-after: always;"></div>

@import "02_wymagania.md"

<div style="page-break-after: always;"></div>

@import "03_architektura.md"

<div style="page-break-after: always;"></div>

@import "04_dane_i_logika.md"

<div style="page-break-after: always;"></div>

@import "05_bezpieczenstwo_eksploatacja.md"

<div style="page-break-after: always;"></div>

@import "06_macierz_sledzenia.md"

<div style="page-break-after: always;"></div>

## Załącznik A. Rejestr decyzji architektonicznych

@import "adr/README.md"

@import "adr/ADR-001-styl-architektury.md"

@import "adr/ADR-002-model-danych.md"

@import "adr/ADR-003-logowanie.md"

@import "adr/ADR-004-platnosci.md"

## Załącznik B. Recenzje i odbiór

Rejestr uwag z recenzji krzyżowej i od Zamawiającego: Issues z etykietami `recenzja`, `uwaga-prowadzacego` i `uwaga-odbioru` w repozytorium. Protokół zdawczo-odbiorczy zostanie dołączony na etapie odbioru.

<div style="page-break-after: always;"></div>

@import "zalaczniki/README.md"
