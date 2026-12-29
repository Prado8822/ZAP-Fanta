# Projekt systemu informatycznego — internetowa wypożyczalnia filmów z dostępem na 72 godziny

**Dokumentacja projektowa** · v0.1 w przygotowaniu · Data wydania do ustalenia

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

| Wersja | Data | Autor(zy) | Zakres zmian | Recenzent |
|---|---|---|---|---|
| v0.1 | W przygotowaniu | Ivan Karabut i Nazar Honcharuk | [README](../README.md) ze składem zespołu, karta projektu z granicami MVP i wstępną macierzą RACI, pięć historii Must Have (FR-01–FR-05), 10 scenariuszy Given/When/Then i powiązania z modułami w matrycy. | Ivan Karabut i Nazar Honcharuk recenzowali wzajemnie zmiany w README. Nazar Honcharuk zatwierdził kartę projektu. Historie czekają na recenzję. |

Historie obejmują wyszukanie filmu, logowanie, złożenie zamówienia, płatność i pierwsze odtworzenie. W spisie treści znajdują się również rozdziały 3–5, które na tym etapie są szablonami.

## Spis treści

1. [Karta Projektu i Uzasadnienie Biznesowe](01_karta_projektu.md)
2. [Specyfikacja Wymagań Systemowych](02_wymagania.md)
3. [Architektura Systemu i Decyzje Technologiczne](03_architektura.md)
4. [Szczegółowy Projekt Danych i Logiki](04_dane_i_logika.md)
5. [Bezpieczeństwo, Infrastruktura i Eksploatacja](05_bezpieczenstwo_eksploatacja.md)
6. [Matryca Śledzenia Wymagań (Traceability Matrix)](06_macierz_sledzenia.md)

Załączniki: [Rejestr decyzji architektonicznych (ADR)](adr/README.md) · [Makiety (opcjonalnie)](zalaczniki/README.md)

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

<!-- Dopisz poniżej (poza komentarzem, od początku linii) dyrektywę dla każdego utworzonego ADR, np. @import "adr/ADR-001-styl-architektury.md" -->

<!-- Opcjonalnie — makiety: dopisz poniżej (poza komentarzem, od początku linii) @import "zalaczniki/README.md" -->

## Załącznik B. Recenzje i odbiór

Rejestr uwag z recenzji krzyżowej i od Zamawiającego: Issues z etykietami `recenzja`, `uwaga-prowadzacego` i `uwaga-odbioru` w repozytorium. Protokół zdawczo-odbiorczy zostanie dołączony na etapie odbioru.
