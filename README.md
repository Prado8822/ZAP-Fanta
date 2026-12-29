# ZAP-Fanta — Internetowa wypożyczalnia filmów

> Projekt systemu informatycznego realizowany w ramach przedmiotu **Zaawansowany projekt zespołowy cz. 1**.
> Produktem semestru jest **Zwarty Dokument Projektowy** (bez implementacji).

| | |
|---|---|
| **Zespół** | Fanta |
| **Temat** | System internetowej wypożyczalni filmów z dostępem na 72 godziny |
| **Zgoda prowadzącego** | Prowadzący zaakceptował temat własny zespołu. |
| **Klient (Zamawiający)** | Niewielki, fikcyjny operator VOD. W rolę zamawiającego wciela się prowadzący zajęcia. |
| **Grupa zajęciowa** | Do ustalenia |
| **Bieżąca wersja** | v0.1 w przygotowaniu — [wydania projektu](https://github.com/Prado8822/ZAP-Fanta/releases) |
| **Status** | W opracowaniu |

## Zespół

| Imię i nazwisko | Rola | Login GitHub |
|---|---|---|
| Ivan Karabut | Project Manager (PM), analityk biznesowy | [@Prado8822](https://github.com/Prado8822) |
| Nazar Honcharuk | Architekt systemu, projektant danych i bezpieczeństwa | [@OwenSide](https://github.com/OwenSide) |

Obaj członkowie zespołu przygotowują dokumentację i wzajemnie recenzują swoje zmiany. Właściciel każdego rozdziału odpowiada za jego kompletność.

## Cel systemu

Klient wypożyczalni może samodzielnie wybrać film, opłacić jego wypożyczenie i sprawdzić, ile czasu pozostało na oglądanie.
Okres 72 godzin rozpoczyna się, gdy system po raz pierwszy zezwoli klientowi na odtworzenie filmu.
Dzięki temu klient zachowuje pełne 72 godziny na oglądanie, a operator może ograniczyć liczbę zgłoszeń dotyczących terminu wygaśnięcia dostępu.

## Zakres v0.1 w przygotowaniu

- README przedstawia zespół, a [karta projektu](docs/01_karta_projektu.md) opisuje cel, sześć modułów, pięć wyłączeń z MVP i wstępny podział odpowiedzialności.
- [Pięć historii Must Have](docs/02_wymagania.md#zestawienie) (FR-01–FR-05) obejmuje wyszukanie filmu, logowanie, zamówienie, płatność i pierwsze odtworzenie.
- [Matryca](docs/06_macierz_sledzenia.md#wiersz-fr-01) łączy każdą historię z modułem i dwoma scenariuszami Given/When/Then. Łącznie opisano 10 scenariuszy.

[Historia wersji](CHANGELOG.md)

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

Statusy: ☐ nie rozpoczęto · ◐ w opracowaniu · ☑ zrecenzowane i scalone.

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
    ├── adr/                  ← ADR-001, ADR-002 …
    ├── diagramy/             ← źródła diagramów spoza Mermaid (.drawio, .puml, .bpmn)
    ├── img/                  ← eksporty diagramów (SVG/PNG)
    └── zalaczniki/           ← prezentacja i protokół odbioru; makiety (opcjonalnie)
```

## Pierwsze 15 minut (Zjazd 1) — instrukcja dla zespołu

1. **PM:** *Use this template → Create a new repository*, nazwa `ZAP-[NazwaZespolu]`, widoczność **Public** (zalecane).
2. **PM:** *Settings → Collaborators*: dodaj wszystkich członków zespołu oraz prowadzącego `@wmwspa`. Każdy przyjmuje zaproszenie.
3. **PM:** *Settings → Branches*: ochrona `main` (wymagany PR + 1 zatwierdzenie). Szczegóły: G03, rozdz. 1.3.
4. **PM:** utwórz etykiety (`rozdz-1` … `rozdz-6`, `adr`, `recenzja`, `uwaga-prowadzacego`, `uwaga-odbioru`, `blokada`, `pytanie-do-klienta`) i kamienie milowe (`v0.5 – Zjazd 2`, `v0.9 – Zjazd 3`, `v1.0 – Odbiór` — termin 48 h przed sesją odbiorczą).
5. **Każdy:** otwórz repozytorium w przeglądarce, naciśnij **`.`** (github.dev) lub sklonuj je lokalnie, utwórz gałąź `feature/rozgrzewka-<login>`, uzupełnij swój wiersz w tabeli **Zespół** powyżej i zgłoś PR.
6. **Każdy:** zrecenzuj PR kolejnej osoby z listy i zatwierdź go (*Approve*).
7. **Zespół:** uzupełnij w `docs/01_karta_projektu.md` cel, zakres (In/Out-of-Scope) i w `docs/02_wymagania.md` ≥ 5 User Stories (Must) → PR → merge → **tag `v0.1`**.

Pełny opis zasad: [CONTRIBUTING.md](CONTRIBUTING.md).

---

<sub>Wszystkie dane w projekcie (osoby, organizacje, liczby) są fikcyjne i służą wyłącznie celom dydaktycznym.</sub>
