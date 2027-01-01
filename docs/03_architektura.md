# 3. Architektura Systemu i Decyzje Technologiczne

**Status — szkic do uzgodnienia przez zespół na Zjeździe 2.** Widoki opisują proponowany wariant MVP zgodny z [kartą projektu](01_karta_projektu.md#mod-01) i [modelami procesów](02_wymagania.md#proc-01).

<a name="c4-01"></a>

## 3.1. C4-01 — Kontekst wypożyczalni

```mermaid
flowchart TB
    Guest(["ACT-01 · Gość"])
    Customer(["ACT-02 · Klient"])
    Editor(["ACT-03 · Redaktor katalogu"])
    Fanta["Fanta<br/>System wypożyczalni filmów"]
    Pay["INT-05 · Operator płatności<br/>System zewnętrzny"]
    Playback["INT-06 · Dostawca odtwarzania<br/>System zewnętrzny"]

    Guest -->|"Wyszukuje filmy i rejestruje konto · HTTPS"| Fanta
    Customer -->|"Loguje się, zamawia, płaci, sprawdza historię<br/>i żąda odtworzenia · HTTPS"| Fanta
    Editor -->|"Loguje się dwuskładnikowo i publikuje oferty · HTTPS"| Fanta
    Fanta -->|"Zleca płatność i pyta o jej stan · HTTPS"| Pay
    Pay -->|"Przekazuje wynik · HTTPS"| Fanta
    Fanta -->|"Przekazuje zgodę i termin dostępu · HTTPS"| Playback
    Playback -->|"Dostarcza film do przeglądarki · HTTPS"| Customer
```

Fanta prowadzi katalog, obsługuje zamówienia i rozstrzyga o prawie do odtworzenia. Operator płatności rozlicza transakcję, a dostawca odtwarzania dostarcza film bezpośrednio do przeglądarki. Rozdzielenie odpowiedzialności pozwala wskazać, kto potwierdza płatność i kto stosuje termin dostępu do transmisji. Administrator infrastruktury (INT-04) pozostaje interesariuszem bez odrębnej roli biznesowej w MVP.

W wariancie [ADR-003](adr/ADR-003-logowanie.md) Fanta sama rejestruje klientów i uwierzytelnia obie role. Dostawca odtwarzania otrzymuje zgodę na seans bez danych logowania użytkownika.

Powiązania obejmują [ACT-01–03](02_wymagania.md#act-01), [INT-05–06](01_karta_projektu.md#int-05), [PROC-01–03](02_wymagania.md#proc-01) i [FR-01–09](02_wymagania.md#zestawienie).

<a name="c4-02"></a>

## 3.2. C4-02 — Kontenery systemu

```mermaid
flowchart TB
    Guest(["ACT-01 · Gość"])
    Customer(["ACT-02 · Klient"])
    Editor(["ACT-03 · Redaktor katalogu"])
    Pay["INT-05 · Operator płatności"]
    Playback["INT-06 · Dostawca odtwarzania"]

    subgraph Fanta["Granica systemu Fanta"]
        Web["Web · aplikacja przeglądarkowa<br/>Katalog, konto, historia, panel redakcji i odtwarzacz"]
        API["API · proponowany monolit modułowy<br/>Logowanie, kontrola sesji, reguły biznesowe i integracje"]
        DB[("Baza danych · kandydat PostgreSQL<br/>Dane biznesowe, poświadczenia i rejestr sesji logowania")]

        Web -->|"Żądania i ciasteczko sesji<br/>REST/JSON przez HTTPS"| API
        API -->|"Odczyt i zapis · SQL przez TLS"| DB
    end

    Guest -->|"Katalog i rejestracja · HTTPS"| Web
    Customer -->|"Logowanie, zamówienia, historia i seanse · HTTPS"| Web
    Editor -->|"Hasło, drugi składnik i publikacja · HTTPS"| Web
    API -->|"Zlecenie i sprawdzanie stanu transakcji · HTTPS"| Pay
    Pay -->|"Powiadomienie lub odpowiedź na zapytanie · HTTPS"| API
    API -->|"Uzgodnienie odtworzenia i granicy dostępu · HTTPS"| Playback
    Playback -->|"Strumień do odtwarzacza w przeglądarce · HTTPS"| Web
```

| Kontener | Odpowiedzialność | Proponowana technologia i komunikacja |
|---|---|---|
| Web | Wspólny interfejs obsługuje rejestrację, logowanie z dodatkowym składnikiem dla redaktora i wylogowanie. Historia pokazuje stan płatności, termin i czas pozostały do końca wypożyczenia. Odtwarzacz pobiera film od dostawcy. | React i TypeScript jako kandydaci. HTTPS dla przeglądarki, REST/JSON dla API. |
| API | Jeden wdrażany backend z modułami Konto, Katalog, Zamówienie, Płatność, Odtwarzanie i Redakcja. Moduł Konto weryfikuje składniki logowania i unieważnia sesje. API sprawdza rolę i własność zasobu przed operacją. | Java i Spring Boot jako kandydaci. REST/JSON dla Web, SQL przez TLS dla bazy. |
| Baza danych | Przechowuje dane biznesowe i egzekwuje ograniczenia integralności. Dane techniczne modułu Konto, w tym skróty haseł, klucze publiczne i rejestr sesji logowania, pozostają oddzielone od danych seansów. | Relacyjna baza danych. PostgreSQL jako kandydat. Spośród kontenerów aplikacji dostęp ma wyłącznie API. |

**Właściciele integracji w API**

- **MOD-04 Płatność** zapisuje próbę przed wysłaniem zlecenia. W wariancie [ADR-004](adr/ADR-004-platnosci.md) odbiera powiadomienia przez [API-11](04_dane_i_logika.md#api-11) i po restarcie oraz okresowo sprawdza u operatora stan nierozstrzygniętych prób. Obie drogi prowadzą do jednego rozliczenia w [SEQ-01](04_dane_i_logika.md#seq-01). Tylko potwierdzona zapłata daje prawo do filmu. Obsługę zapytań i powiadomień trzeba potwierdzić z operatorem.
- **MOD-05 Odtwarzanie** sprawdza prawo i termin oraz wymienia dane z dostawcą. 72 godziny biegną od pierwszej udanej zgody na odtworzenie. Odmowa przed aktywacją nie rozpoczyna odliczania, a wznowienie nie zmienia pierwotnego terminu. Trzeba potwierdzić, jak dostawca egzekwuje koniec dostępu w trwającym seansie oraz jakie informacje może przekazać po przerwaniu połączenia. Limit równoczesnych seansów i reguły zwalniania miejsca pozostają otwarte.

Powiązania z wymaganiami i weryfikacją są opisane w [matrycy](06_macierz_sledzenia.md#powiazania-architektury).

## 3.3. Stos technologiczny i uzasadnienie wyboru

| Warstwa | Propozycja | Uzasadnienie i zakres ustaleń |
|---|---|---|
| Web | React i TypeScript | Wspólny interfejs przeglądarkowy (OGR-01, NFR-07–08). Na warsztacie porównać z generowaniem stron po stronie serwera. |
| Backend | Java i Spring Boot | Wydzielone moduły, wspólna kontrola dostępu i lokalne transakcje (FR-04–05, FR-09, NFR-02 i NFR-05). Wersje i kompetencje zespołu wykonawczego do sprawdzenia. |
| Baza | PostgreSQL | Wspólna transakcja dla zapłaty i prawa oraz osobna dla pierwszej zgody i seansu. [ADR-002](adr/ADR-002-model-danych.md) opisuje wpływ blokad na czas decyzji (NFR-02). Odtworzenie danych wymaga osobnego projektu i próby (NFR-04). |
| Protokoły | HTTPS oraz REST/JSON dla Web–API | Wspólny kontrakt aplikacji. Protokoły i formaty kontraktów dostawców do zweryfikowania. |
| Tożsamość | Konta lokalne, sesje serwerowe i WebAuthn dla redaktora | [ADR-003](adr/ADR-003-logowanie.md) porównuje obsługę kont i wylogowania z usługą zewnętrzną. [Model sesji](05_bezpieczenstwo_eksploatacja.md#sesja-logowania) opisuje odwołanie dostępu i drugi składnik (FR-02, FR-06, NFR-06). |
| Uruchomienie | Do uzgodnienia | Ustalić hosting, monitoring i warunki odtworzenia (NFR-03–04). |

Wartości progowe i warunki pomiarów NFR pozostają [propozycjami do uzgodnienia](02_wymagania.md#jakosc). Wybór technologii sam w sobie nie potwierdza osiągnięcia progów.

## 3.4. Kluczowe decyzje architektoniczne (ADR)

| ID | Decyzja | Status | Powiązania |
|---|---|---|---|
| [ADR-001](adr/ADR-001-styl-architektury.md) | Styl architektury API dla MVP | Proponowana | FR-03–05, FR-07–09, NFR-01–06, OGR-01 |
| [ADR-002](adr/ADR-002-model-danych.md) | Model danych i współbieżność operacji | Proponowana | FR-03–05, FR-08–09, NFR-02, NFR-04–05 |
| [ADR-003](adr/ADR-003-logowanie.md) | Logowanie i unieważnianie sesji | Proponowana | [FR-02, FR-06, NFR-06](06_macierz_sledzenia.md#adr-003) |
| [ADR-004](adr/ADR-004-platnosci.md) | Potwierdzenie płatności i uzgadnianie stanu | Proponowana | [FR-04, FR-09, RB-02](06_macierz_sledzenia.md#adr-004) |

[ERD-01](04_dane_i_logika.md#erd-01) rozwija kontener bazy danych z C4-02. [RI-01–06](04_dane_i_logika.md#reguly-integralnosci) rozdzielają ograniczenia bazy i obowiązki API. [Matryca](06_macierz_sledzenia.md#powiazania-ri) wskazuje przypadki do sprawdzenia.

[Rejestr ADR](adr/README.md) obejmuje decyzje udokumentowane na tym etapie.
