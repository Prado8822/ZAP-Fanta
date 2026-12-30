# ZAP-Fanta — Internetowa wypożyczalnia filmów

> Projekt systemu informatycznego realizowany w ramach przedmiotu **Zaawansowany projekt zespołowy cz. 1**.
> Produktem semestru jest **Zwarty Dokument Projektowy** (bez implementacji).

| Metryka projektu | Ustalenia |
|---|---|
| **Zespół** | Fanta |
| **Temat** | System internetowej wypożyczalni filmów z dostępem na 72 godziny |
| **Zgoda prowadzącego** | Prowadzący zaakceptował temat własny zespołu. |
| **Zamawiający** | Niewielki, fikcyjny operator VOD. W rolę zamawiającego wciela się prowadzący zajęcia. |
| **Grupa zajęciowa** | Do ustalenia |
| **Ostatnie wydanie** | [v0.1](https://github.com/Prado8822/ZAP-Fanta/releases/tag/v0.1) · opublikowano 29.12.2026 |
| **W przygotowaniu** | v0.5 · rozdziały 1 i 2 do przeglądu na Zjeździe 2 |

## Zespół

| Imię i nazwisko | Rola | Login GitHub |
|---|---|---|
| Ivan Karabut | Project Manager (PM), analityk biznesowy | [@Prado8822](https://github.com/Prado8822) |
| Nazar Honcharuk | Architekt systemu, projektant danych i bezpieczeństwa | [@OwenSide](https://github.com/OwenSide) |

Obaj członkowie zespołu przygotowują dokumentację i wzajemnie recenzują swoje zmiany. Właściciel każdego rozdziału odpowiada za jego kompletność.

## Cel systemu

Wypożyczalnia chce skrócić oczekiwanie na dostęp po zapłacie, ograniczyć liczbę pytań o termin wypożyczenia i rzadziej poprawiać ceny opublikowanych ofert. [Karta projektu](docs/01_karta_projektu.md#cel-01) podaje trzy mierniki i proponowane wartości do uzgodnienia z zamawiającym.

Klient wybiera jeden film. Po potwierdzeniu zapłaty otrzymuje prawo do jego uruchomienia. **72 godziny biegną od pierwszej zgody na odtworzenie.** Po wznowieniu seansu obowiązuje pierwotny termin wygaśnięcia. Klient może go sprawdzić w historii wypożyczeń.

## Zakres v0.5 w przygotowaniu

| Pytanie | Gdzie znaleźć odpowiedź |
|---|---|
| Kto korzysta z wypożyczalni i co obejmuje MVP? | [Sześć modułów i pięć wyłączeń](docs/01_karta_projektu.md#mod-01), [trzy role i ich uprawnienia](docs/02_wymagania.md#act-01) |
| Jak oferta trafia do klienta? | [Publikacja oferty](docs/02_wymagania.md#proc-03), [zamówienie i płatność](docs/02_wymagania.md#proc-01), [uruchomienie i zakończenie seansu](docs/02_wymagania.md#proc-02) |
| Jak sprawdzimy wymagania? | [15 historii](docs/02_wymagania.md#zestawienie) (9 Must Have, 3 Should Have i 3 Could Have), 38 scenariuszy Given/When/Then i [8 wymagań jakościowych](docs/02_wymagania.md#jakosc) |
| Jak prześledzić decyzję o dostępie? | [Przykład od zapłaty do wygaśnięcia](docs/06_macierz_sledzenia.md#granica-czasu) i [powiązania z celami](docs/06_macierz_sledzenia.md#cele-biznesowe) |

[Historia wersji](CHANGELOG.md) · [Wydania projektu](https://github.com/Prado8822/ZAP-Fanta/releases)

## Zwarty Dokument Projektowy

| Rozdz. | Plik | Właściciel | Status |
|---|---|---|---|
| — | [Strona tytułowa, historia zmian, spis treści](docs/00_zwarty_dokument.md) | Ivan Karabut | ◐ |
| 1 | [Karta Projektu i Uzasadnienie Biznesowe](docs/01_karta_projektu.md) | Ivan Karabut | ◐ |
| 2 | [Specyfikacja Wymagań Systemowych](docs/02_wymagania.md) | Ivan Karabut | ◐ |
| 3 | [Architektura Systemu i Decyzje Technologiczne](docs/03_architektura.md) | Nazar Honcharuk | ☐ |
| 4 | [Szczegółowy Projekt Danych i Logiki](docs/04_dane_i_logika.md) | Nazar Honcharuk | ☐ |
| 5 | [Bezpieczeństwo, Infrastruktura i Eksploatacja](docs/05_bezpieczenstwo_eksploatacja.md) | Nazar Honcharuk | ☐ |
| 6 | [Matryca Śledzenia Wymagań](docs/06_macierz_sledzenia.md) | Nazar Honcharuk | ◐ |
| — | [Rejestr decyzji architektonicznych (ADR)](docs/adr/README.md) | Nazar Honcharuk | ☐ |

◐ w opracowaniu · ☐ do opracowania

Rozdziały 1 i 2 czekają na wspólny przegląd. Rozdziały 3–5 i rejestr ADR mają na razie postać szablonów. [Kontrola pokrycia](docs/06_macierz_sledzenia.md#pokrycie) pokazuje, które powiązania trzeba uzupełnić po opracowaniu projektu technicznego.

## Struktura repozytorium

```text
/
├── README.md                 ← ten plik
├── CONTRIBUTING.md           ← zasady pracy zespołu (gałęzie, PR, recenzje)
├── CHANGELOG.md              ← historia wersji
├── .github/                  ← szablony PR i Issues
└── docs/
    ├── 00_zwarty_dokument.md ← scalenie rozdziałów do PDF
    ├── 01_karta_projektu.md … 06_macierz_sledzenia.md
    ├── adr/                  ← rejestr i szablon decyzji
    ├── diagramy/             ← źródła diagramów spoza Mermaid (.drawio, .puml, .bpmn)
    ├── img/                  ← eksporty diagramów (SVG/PNG)
    └── zalaczniki/           ← prezentacja, protokół odbioru i opcjonalne makiety
```

## Praca zespołu

[Zasady współpracy](CONTRIBUTING.md) · [Podział odpowiedzialności](docs/01_karta_projektu.md#raci) · [Zadania](https://github.com/Prado8822/ZAP-Fanta/issues) · [Recenzje zmian](https://github.com/Prado8822/ZAP-Fanta/pulls)

Dane wypożyczalni, filmów i zamówień w scenariuszach są przykładowe.
