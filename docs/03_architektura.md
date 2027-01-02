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
        Web["Web · React i TypeScript<br/>Katalog, konto, historia, panel redakcji i odtwarzacz"]
        API["API · Java i Spring Boot<br/>Logowanie, kontrola sesji, reguły biznesowe i integracje"]
        DB[("Baza danych · kandydat PostgreSQL<br/>Dane biznesowe, poświadczenia i rejestr sesji logowania")]

        Web -->|"Żądania Web<br/>REST/JSON przez HTTPS"| API
        API -->|"Odczyt i zapis · SQL przez TLS"| DB
    end

    Guest -->|"Katalog i rejestracja · HTTPS"| Web
    Customer -->|"Logowanie, zamówienia, historia i seanse · HTTPS"| Web
    Editor -->|"Hasło, drugi składnik i publikacja · HTTPS"| Web
    API <-->|"Zlecenie, odczyt stanu<br/>i wynik API-11 · HTTPS"| Pay
    API -->|"Sterowanie seansem<br/>HTTPS"| Playback
    Playback -->|"Strumień do odtwarzacza w przeglądarce · HTTPS"| Web
```

| Kontener | Odpowiedzialność | Proponowana technologia | Komunikacja |
|---|---|---|---|
| Web | Pokazuje katalog, formularze konta, historię z terminem dostępu i panel redaktora. Odtwarzacz pobiera film bezpośrednio od dostawcy. | React i TypeScript | Przeglądarka pobiera Web przez HTTPS. Wywołuje API przez REST/JSON po HTTPS pod tym samym adresem. Strumień pochodzi z osobnego adresu HTTPS dostawcy. |
| API | Jeden wdrażany monolit modułowy obsługuje sześć modułów MVP. Podejmuje decyzje o dostępie i rozlicza płatności niezależnie od powrotu użytkownika do Web. | Java i Spring Boot | Wejście z Web i osobna ścieżka powiadomień operatora przez HTTPS. Połączenia wychodzące do obu dostawców przez HTTPS, do bazy przez JDBC z TLS. |
| Baza danych | Przechowuje [dane biznesowe](04_dane_i_logika.md#erd-01) i wymusza ograniczenia integralności. Rejestr sesji logowania i poświadczenia są oddzielone od danych seansów. | PostgreSQL | Tylko API spośród aplikacji wysyła SQL w protokole PostgreSQL przez TLS. Baza pozostaje w sieci prywatnej. |

<a name="c4-03"></a>

### C4-03 — Komponenty API

```mermaid
flowchart TB
    Web["Web"]
    Pay["INT-05 · Operator płatności"]
    Player["INT-06 · Dostawca odtwarzania"]
    DB[("Baza danych")]

    subgraph Api["API · monolit"]
        Gate["Wejście Web<br/>sesja, rola, CSRF"]
        Account["MOD-01<br/>Konto"]
        Catalog["MOD-02<br/>Katalog"]
        Orders["MOD-03<br/>Zamówienie"]
        Billing["MOD-04<br/>Płatność"]
        Access["MOD-05<br/>Odtwarzanie"]
        Editor["MOD-06<br/>Redakcja"]
        Events["Wejście API-11<br/>weryfikacja operatora"]
        Adapter["Adapter odtwarzania"]

        Gate -->|"konto i sesja"| Account
        Gate -->|"wyszukiwanie"| Catalog
        Gate -->|"publikacja"| Editor
        Gate -->|"zamówienie i historia"| Orders
        Orders -->|"warunki oferty"| Catalog
        Gate -->|"zlecenie klienta"| Billing
        Events -->|"zweryfikowany wynik"| Billing
        Gate -->|"seans klienta"| Access
        Access -->|"gotowość, zgoda, stop"| Adapter
    end

    Web -->|"REST/JSON · HTTPS"| Gate
    Pay -->|"powiadomienie · HTTPS"| Events
    Billing -->|"zlecenie i stan<br/>HTTPS"| Pay
    Adapter -->|"sterowanie · HTTPS"| Player
    Api --->|"SQL<br/>TLS"| DB
```

Widok rozwija kontener API z [C4-02](#c4-02). Strzałki wewnętrzne oznaczają wywołania w jednym procesie, a połączenie z bazą pokazano raz dla całego API. Rozdzielenie wejść pozwala sprawdzić, kto może zlecić płatność, a kto może przekazać jej wynik.

#### Od żądania do decyzji

**Wejście Web** stosuje [macierz RBAC](05_bezpieczenstwo_eksploatacja.md#rbac) również przy bezpośrednim wywołaniu i ponowieniu. Dla operacji chronionej pyta Konto o ważność sesji, stan konta i aktualną rolę. Brak ważnej sesji daje `401`, brak uprawnienia `403`, a niedostępny rejestr sesji `503`. Przy zmianie stanu z Web sprawdza też token CSRF. Identyfikator konta odczytuje z sesji wskazanej przez ciasteczko i przekazuje go modułom.

| Moduł i kontrakty | Odpowiedzialność i współpraca |
|---|---|
| [MOD-01 Konto](01_karta_projektu.md#mod-01) · [API-02](04_dane_i_logika.md#api-02), [API-06](04_dane_i_logika.md#api-06), [API-10](04_dane_i_logika.md#api-10) | Rejestruje tylko klientów. Weryfikuje składniki logowania i prowadzi [sesje logowania](05_bezpieczenstwo_eksploatacja.md#sesja-logowania). Wyzwanie dla redaktora (`202`) jeszcze nie tworzy sesji. Wylogowanie odwołuje bieżącą sesję. |
| [MOD-02 Katalog](01_karta_projektu.md#mod-02) · [API-01](04_dane_i_logika.md#api-01) | Udostępnia wszystkim tylko opublikowane oferty. Modułowi Zamówienie zwraca aktualne warunki wskazanej oferty. |
| [MOD-03 Zamówienie](01_karta_projektu.md#mod-03) · [API-03](04_dane_i_logika.md#api-03), [API-09](04_dane_i_logika.md#api-09) | Porównuje warunki z Katalogu z zaakceptowanymi przez klienta i zapisuje cenę zamówienia. W historii ogranicza zbiór do konta z sesji przed filtrowaniem po `order_id`. Odczytuje stan zapłaty i termin wypożyczenia. |
| [MOD-04 Płatność](01_karta_projektu.md#mod-04) · [API-04](04_dane_i_logika.md#api-04), [API-11](04_dane_i_logika.md#api-11) | W API-04 sprawdza właściciela zamówienia przed obsługą klucza ponowienia. Zapisuje próbę przed zleceniem. Rozlicza wynik z wejścia API-11 i z kontrolnego odczytu stanu według tych samych reguł. |
| [MOD-05 Odtwarzanie](01_karta_projektu.md#mod-05) · [API-05](04_dane_i_logika.md#api-05), [API-08](04_dane_i_logika.md#api-08), [API-12](04_dane_i_logika.md#api-12) | Sprawdza właściciela, prawo, czas i stan seansu. Przy nowym seansie sprawdza też wolne miejsce. Tylko ten moduł zleca adapterowi kontakt z [dostawcą](04_dane_i_logika.md#dostawca-odtwarzania). |
| [MOD-06 Redakcja](01_karta_projektu.md#mod-06) · [API-07](04_dane_i_logika.md#api-07) | Przy każdej publikacji wymaga roli `EDITOR` i potwierdzenia obu składników. W [SEQ-03](04_dane_i_logika.md#seq-03) sprawdza cenę i konflikt, po czym zapisuje razem ewentualny nowy film, ofertę i zdarzenie audytowe. Katalog widzi ofertę po zatwierdzeniu całości. |

**Właściciela zasobu** sprawdza moduł obsługujący operację. Dla seansu dochodzi do `RentalOrder.account_id` przez `PlaybackSession → Rental → RentalOrder`. [Kontrola](05_bezpieczenstwo_eksploatacja.md#kontrola-wlasciciela) poprzedza ujawnienie stanu, zwrot wyniku ponowienia i kontakt z dostawcą. Cudzy i nieistniejący zasób dają takie samo `404`. Przykładowo w API-08 tylko właściciel zakończonego seansu dostanie ponownie `204`.

#### Rozliczenie płatności i aktywacja wypożyczenia

- **[SEQ-01](04_dane_i_logika.md#seq-01) — zapłata.** Wejście [API-11](05_bezpieczenstwo_eksploatacja.md#operator-api-11) w MOD-04 sprawdza nadawcę, integralność komunikatu i uprawnienie operatora przy każdej dostawie, także duplikatu, przed odczytem zamówienia. Samo ciasteczko klienta daje `401`. Po restarcie i okresowo Płatność pyta operatora o próby `UNKNOWN` i zaległe `PENDING`. Po otrzymaniu wiarygodnego wyniku z dowolnej z tych dróg blokuje zamówienie, potem próbę, porównuje referencję, kwotę, walutę i stan. Zgodne potwierdzenie zapisuje atomowo jako `CONFIRMED`, `PAID` i jedno wypożyczenie bez dat aktywacji. Dokładna kopia w API-11 daje `204` bez zmian, sprzeczność `409`. Odmowa i brak potwierdzenia nie przyznają prawa.
- **[SEQ-02](04_dane_i_logika.md#seq-02) — zgoda na seans.** Adapter sprawdza gotowość dostawcy poza transakcją. Po jej potwierdzeniu Odtwarzanie blokuje konto i wypożyczenie, ponownie sprawdza właściciela, termin, klucz i limit. Pierwsza udana zgoda ustala w jednej transakcji początek, koniec za 72 godziny i seans. Dopiero po zatwierdzeniu adapter przekazuje zgodę do `expires_at`. Odmowa przed aktywacją nie uruchamia zegara. Wznowienie i zakończenie zachowują termin. Od `expires_at` API odmawia kontynuacji, a dostawca ma przerwać transmisję.

Wszystkie wywołania dostawców odbywają się poza transakcjami bazy. [Matryca kontroli komponentów](06_macierz_sledzenia.md#komponenty-api) łączy oba wejścia i moduły z procesami oraz przypadkami odmowy. [Powiązania architektury](06_macierz_sledzenia.md#powiazania-architektury) obejmują też Web i bazę.

<a name="stos"></a>

## 3.3. Stos technologiczny i uzasadnienie wyboru

**Propozycja na 02.01.2027.** Wskazujemy linie wersji do oceny. Przed wdrożeniem trzeba dobrać aktualne poprawki, potwierdzić wsparcie i kompetencje zespołu oraz sprawdzić cały zestaw w środowisku testowym.

| Warstwa | Technologia i wersja | Uzasadnienie i sposób oceny | Alternatywa | Powiązanie |
|---|---|---|---|---|
| Web | [React 19.3.x](https://react.dev/versions) i [TypeScript 7.1.x](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/) | Dla [OGR-01](01_karta_projektu.md#ogr-01) proponujemy wspólny widok historii i odtwarzacza. Typy odpowiedzi API-09 pozwolą odróżnić brak prawa, prawo przed aktywacją i ustalony termin. Sprawdzimy czytelność czasu (NFR-07) i dziewięć historii w sześciu wersjach przeglądarek (NFR-08). | Strony generowane na serwerze z osobnym skryptem odtwarzacza | [ADR-001](adr/ADR-001-styl-architektury.md) |
| API | [Java 25 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html) i [Spring Boot 4.1.x](https://docs.spring.io/spring-boot/4.1/system-requirements.html) | Jeden proces na instancję pozwala współdzielić kontrolę dostępu (NFR-05) i lokalne transakcje. Zmierzymy p95 wyszukiwania i decyzji o seansie, w tym koszt blokad i sprawdzenia gotowości (NFR-01–02). | Osobne usługi z niezależnym skalowaniem i dodatkowymi wywołaniami sieciowymi | [ADR-001](adr/ADR-001-styl-architektury.md) |
| Baza danych | [PostgreSQL 18.x](https://www.postgresql.org/support/versioning/) | Blokady i ograniczenia chronią przed podwójnym przyznaniem prawa. [Kopia bazowa i WAL](https://www.postgresql.org/docs/18/continuous-archiving.html) pozwalają zaplanować [próbę DR-01](05_bezpieczenstwo_eksploatacja.md#proba-dr) dla NFR-04. | Model dokumentowy z osobną kontrolą spójności między dokumentami | [ADR-002](adr/ADR-002-model-danych.md) |
| Uwierzytelnianie | Konta lokalne, sesje serwerowe, WebAuthn dla redaktora | Oba węzły sprawdzają ten sam rejestr odwołań i potwierdzenie drugiego składnika przy publikacji (NFR-05–06). | Zewnętrzny dostawca tożsamości | [ADR-003](adr/ADR-003-logowanie.md) |
| Komunikacja | REST/JSON pod `/api/v1`, HTTPS z proponowanym TLS 1.3 lub 1.2 | Web korzysta z [kontraktów](04_dane_i_logika.md#kontrakty-api). Powiadomienie i kontrolny odczyt stanu pozwalają wznowić rozliczenie po awarii bramki bez otwartej przeglądarki. Dostępność API mierzymy osobno przez API-09 (NFR-03, DR-02). | GraphQL dla Web, sam okresowy odczyt stanu dla płatności | [ADR-004](adr/ADR-004-platnosci.md) |
| Uruchomienie | Dwa węzły z tą samą wersją Web i API oraz jedna prywatna baza | W [wariancie produkcyjnym](05_bezpieczenstwo_eksploatacja.md#srodowiska) sprawdzimy dostępność przy wyłączeniu węzła i odtworzenie wspólnej bazy (NFR-03–04). | Jeden węzeł z przerwą na wdrożenie | [ADR-001](adr/ADR-001-styl-architektury.md) |

**Zgodność wersji i wsparcie**

- [Dokumentacja React](https://react.dev/learn/typescript) opisuje pliki TSX oraz pakiety `@types/react` i `@types/react-dom`. Dokładny zestaw z React DOM 19.3.x, typami i kompilatorem wymaga próbnej kompilacji i testów NFR-08. Nie zakładamy wieloletniego wsparcia tej pary.
- Java 25 mieści się w zakresie 17–27 wskazanym dla Spring Boot 4.1.4. [Linia 4.1](https://spring.io/blog/2026/06/10/spring-boot-4/) ukazała się w czerwcu 2026 r. [Polityka Spring](https://spring.io/support-policy/) przewiduje co najmniej 13 miesięcy wsparcia od udostępnienia linii 4.1. Dystrybucję JDK i jej warunki aktualizacji trzeba wybrać osobno.
- Wsparcie PostgreSQL 18 zaplanowano do 14.11.2030. [Zestaw zależności Spring Boot 4.1](https://docs.spring.io/spring-boot/4.1/appendix/dependency-versions/coordinates.html) obejmuje pgJDBC. Java 25 i PostgreSQL 18 spełniają [wymagania sterownika](https://jdbc.postgresql.org/download/). Do sprawdzenia pozostają połączenie z TLS, współbieżne zapisy i odtworzenie z WAL.

[Progi NFR i warunki pomiarów](02_wymagania.md#jakosc) pozostają propozycjami. Zgodność zakresów wersji nie potwierdza wyników pomiarów.

## 3.4. Kluczowe decyzje architektoniczne (ADR)

| ID | Decyzja | Status | Powiązania |
|---|---|---|---|
| [ADR-001](adr/ADR-001-styl-architektury.md) | Styl architektury API dla MVP | Proponowana | FR-03–05, FR-07–09, NFR-01–06, OGR-01 |
| [ADR-002](adr/ADR-002-model-danych.md) | Model danych i współbieżność operacji | Proponowana | FR-03–05, FR-08–09, NFR-02, NFR-04–05 |
| [ADR-003](adr/ADR-003-logowanie.md) | Logowanie i unieważnianie sesji | Proponowana | [FR-02, FR-06, NFR-06](06_macierz_sledzenia.md#adr-003) |
| [ADR-004](adr/ADR-004-platnosci.md) | Potwierdzenie płatności i uzgadnianie stanu | Proponowana | [FR-04, FR-09, RB-02](06_macierz_sledzenia.md#adr-004) |

[ERD-01](04_dane_i_logika.md#erd-01) rozwija kontener bazy danych z C4-02. [RI-01–06](04_dane_i_logika.md#reguly-integralnosci) rozdzielają ograniczenia bazy i obowiązki API. [Matryca](06_macierz_sledzenia.md#powiazania-ri) wskazuje przypadki do sprawdzenia.

**Do uzgodnienia przed przyjęciem decyzji**

- **ADR-001 i ADR-002.** Potwierdzić hosting, koszty, profil obciążenia i zachowanie dwóch instancji API przy wspólnej bazie. Sprawdzić czas oczekiwania na blokady oraz [odtworzenie pierwotnych dat aktywacji](05_bezpieczenstwo_eksploatacja.md#uzgodnienie-dr).
- **ADR-003.** Ustalić procedurę odzyskania dostępu przez redaktora, czas ważności sesji i zasady ponownego logowania przy aktywnej sesji.
- **ADR-004.** Uzgodnić format i uwierzytelnienie powiadomień, odczyt po `payment_id`, harmonogram kontroli, dostęp do rejestru za okres utraty danych i czas przywrócenia bramki.
- **Granice integracji.** Ustalić z dostawcą format komunikatów, sposób wstępnej kontroli gotowości i przerwania transmisji w chwili wygaśnięcia. Uzgodnić limit seansów i sposób zwalniania miejsca po zerwaniu połączenia. Role dostawców i retencję danych ocenić w ramach [§5.2](05_bezpieczenstwo_eksploatacja.md#rodo).

[Rejestr ADR](adr/README.md) obejmuje decyzje udokumentowane na tym etapie.
