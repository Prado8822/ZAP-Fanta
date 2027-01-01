# Rejestr decyzji architektonicznych (ADR)

ADR (*Architecture Decision Record*) to krótki zapis jednej istotnej decyzji projektowej: kontekstu, rozważanych wariantów, wyboru i konsekwencji. Minimum w projekcie to **3 ADR**.

**Nowy ADR:** skopiuj [`ADR-000-szablon.md`](ADR-000-szablon.md) jako `ADR-NNN-krotki-opis.md`, uzupełnij go, dopisz wiersz poniżej i zgłoś PR z etykietą `adr`.

| ID | Tytuł | Status | Data przyjęcia | Powiązane wymagania |
|---|---|---|---|---|
| [ADR-001](ADR-001-styl-architektury.md) | Styl architektury API dla MVP | Proponowana | Do ustalenia | [FR-03–05, FR-07–09](../02_wymagania.md#zestawienie), [NFR-01–06](../02_wymagania.md#jakosc), [OGR-01](../01_karta_projektu.md#ogr-01) |
| [ADR-002](ADR-002-model-danych.md) | Model danych i współbieżność operacji | Proponowana | Do ustalenia | [FR-03–05, FR-08–09](../02_wymagania.md#zestawienie), [NFR-02, NFR-04–05](../02_wymagania.md#jakosc), [RI-01–06](../04_dane_i_logika.md#reguly-integralnosci) |
| [ADR-003](ADR-003-logowanie.md) | Logowanie i unieważnianie sesji | Proponowana | Do ustalenia | [FR-02](../02_wymagania.md#fr-02), [FR-06](../02_wymagania.md#fr-06), [NFR-06](../02_wymagania.md#nfr-06) |
| [ADR-004](ADR-004-platnosci.md) | Potwierdzenie płatności i uzgadnianie stanu | Proponowana | Do ustalenia | [FR-04](../02_wymagania.md#fr-04), [FR-09](../02_wymagania.md#fr-09), [RB-02](../02_wymagania.md#rb-02) |

[Matryca](../06_macierz_sledzenia.md#adr-003) łączy propozycję logowania z przypadkami kontrolnymi. Dla płatności opisano [próby po awarii i przy powtórzeniu wyniku](../06_macierz_sledzenia.md#kontrola-platnosci).

**Przykładowe tematy decyzji:** styl architektury (monolit modularny / mikroserwisy), rodzaj bazy danych, framework frontendu i backendu, sposób uwierzytelniania, komunikacja synchroniczna lub asynchroniczna (kolejka), hosting (chmura / on-premise), integracja z systemem zewnętrznym (API / import plików), strategia kopii zapasowych.
