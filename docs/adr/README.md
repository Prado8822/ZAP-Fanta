# Rejestr decyzji architektonicznych (ADR)

ADR (*Architecture Decision Record*) to krótki zapis jednej istotnej decyzji projektowej: kontekstu, rozważanych wariantów, wyboru i konsekwencji. Minimum w projekcie to **3 ADR**.

**Nowy ADR:** skopiuj [`ADR-000-szablon.md`](ADR-000-szablon.md) jako `ADR-NNN-krotki-opis.md`, uzupełnij go, dopisz wiersz poniżej i zgłoś PR z etykietą `adr`.

| ID | Tytuł | Status | Data przyjęcia | Powiązane wymagania |
|---|---|---|---|---|
| [ADR-001](ADR-001-styl-architektury.md) | Styl architektury API dla MVP | Proponowana | Do ustalenia | [FR-03–05, FR-07–09](../02_wymagania.md#zestawienie), [NFR-01–06](../02_wymagania.md#jakosc), [OGR-01](../01_karta_projektu.md#ogr-01) |

Dalsze tematy to model przechowywania i współbieżności, tożsamość użytkowników oraz uzgadnianie wyników płatności.

**Przykładowe tematy decyzji:** styl architektury (monolit modularny / mikroserwisy), rodzaj bazy danych, framework frontendu i backendu, sposób uwierzytelniania, komunikacja synchroniczna lub asynchroniczna (kolejka), hosting (chmura / on-premise), integracja z systemem zewnętrznym (API / import plików), strategia kopii zapasowych.
