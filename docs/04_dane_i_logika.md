# 4. Szczegółowy Projekt Danych i Logiki

**Status — propozycja do recenzji.** Model logiczny i kontrakty rozwijają [PROC-01](02_wymagania.md#proc-01) oraz [C4-02](03_architektura.md#c4-02). Typy i ograniczenia bazodanowe są propozycją dla relacyjnej bazy danych. Uzasadnienie wyboru modelu i granic transakcji zawiera [ADR-002](adr/ADR-002-model-danych.md).

## 4.1. Logiczny i fizyczny model bazy danych

<a name="erd-01"></a>

### ERD-01 — Model wypożyczalni

```mermaid
erDiagram
    Account ||--o{ RentalOrder : "składa"
    Film ||--o{ Offer : "ma ofertę"
    Offer ||--o{ RentalOrder : "dotyczy oferty"
    RentalOrder ||--o{ Payment : "ma próby płatności"
    RentalOrder ||--o| Rental : "daje prawo po zapłacie"
    Rental ||--o{ PlaybackSession : "obejmuje seanse"
    Account |o--o{ AuditEvent : "inicjuje zdarzenie"

    Account {
        uuid account_id PK
        varchar login UK
        enum role
        enum status
    }
    Film {
        uuid film_id PK
        varchar title
        integer release_year
        varchar genre
    }
    Offer {
        uuid offer_id PK
        uuid film_id FK
        text description
        decimal price
        char currency
        enum status
    }
    RentalOrder {
        uuid order_id PK
        uuid account_id FK
        uuid offer_id FK
        decimal amount
        char currency
        enum order_status
        varchar request_key
        timestamptz created_at
    }
    Payment {
        uuid payment_id PK
        uuid order_id FK
        varchar request_key
        varchar provider_transaction_id UK
        decimal amount
        char currency
        enum payment_status
        timestamptz created_at
        timestamptz confirmed_at
    }
    Rental {
        uuid rental_id PK
        uuid order_id FK, UK
        timestamptz granted_at
        timestamptz activated_at
        timestamptz expires_at
    }
    PlaybackSession {
        uuid playback_session_id PK
        uuid rental_id FK
        varchar request_key
        timestamptz started_at
        timestamptz ended_at
        enum status
    }
    AuditEvent {
        uuid event_id PK
        uuid account_id FK
        enum event_type
        varchar resource_id
        timestamptz occurred_at
    }
```

Każde zamówienie łączy jedno konto z jedną ofertą filmu. Konto i oferta mogą istnieć bez zamówień. Jeden film może mieć wiele ofert lub nie mieć żadnej. Oddzielne próby płatności pozwalają zachować historię odmowy i późniejszego sukcesu dla tego samego zamówienia.

Zamówienie ma od zera do wielu prób i najwyżej jedno wypożyczenie. Każdy seans należy do jednego wypożyczenia, które może jeszcze nie mieć seansów. Konto może mieć wiele wpisów w dzienniku lub nie mieć żadnego. Zdarzenie ma najwyżej jednego autora z kontem.

<a name="slownik-danych"></a>

### Słownik danych

**Klucze.** PK oznacza klucz główny, FK odwołanie do wskazanego pola, UK unikalność. Zapis „UK z” oznacza unikalność pary. Diagram pokazuje UK pojedynczych pól, słownik uzupełnia klucze złożone i warunki. Brak klucza oznaczamy kreską. Każdy PK jest obowiązkowy i unikalny.

**Dane osobowe (DO).** B oznacza identyfikator logowania, P dane powiązane z osobą przez konto lub historię, a kreska dane katalogowe. Dla dziennika przyjmujemy ostrożnie P również wtedy, gdy powiązanie wynika z zasobu. Oznaczenia służą do dalszej analizy w rozdziale 5. Dane karty pozostają u operatora.

**Konwencje.** Proponujemy czasy w UTC, kwoty z dwoma miejscami po przecinku i kody walut z jednej listy. Ograniczenie do PLN jest [propozycją OGR-02](01_karta_projektu.md#ogr-02). Typy, długości, nazwy stanów i sposób logowania wymagają uzgodnienia. Sesja logowania i seans odtwarzania mają różne cele. Słownik opisuje dane biznesowe, bez przesądzania o przechowywaniu poświadczeń.

<a name="account"></a>

#### Account — konto

| Atrybut | Typ | Wymagany | Klucze | DO | Znaczenie i ograniczenia |
|---|---|---|---|---|---|
| `account_id` | UUID | Tak | PK | P | Identyfikuje właściciela zamówień lub autora publikacji. |
| `login` | VARCHAR(128) | Tak | UK | B | Niepusty identyfikator logowania po normalizacji. Format i zasady porównywania do uzgodnienia. |
| `role` | ENUM | Tak | — | P | Uprawnienia konta. Rejestracja nadaje `CUSTOMER`, rola `EDITOR` wymaga odrębnego nadania. |
| `status` | ENUM | Tak | — | P | `ACTIVE` pozwala na logowanie, `BLOCKED` je wyklucza. |

<a name="film"></a>

#### Film — film w katalogu

| Atrybut | Typ | Wymagany | Klucze | DO | Znaczenie i ograniczenia |
|---|---|---|---|---|---|
| `film_id` | UUID | Tak | PK | — | Identyfikuje pojedynczy film niezależnie od liczby ofert. |
| `title` | VARCHAR(255) | Tak | — | — | Niepusty tytuł do wyszukiwania. Sam tytuł nie przesądza o duplikacie. |
| `release_year` | INTEGER | Nie | — | — | Rok premiery, jeśli znany. Zakres 1–9999, pomocny przy rozróżnianiu tytułów. |
| `genre` | VARCHAR(64) | Nie | — | — | Gatunek dla opcjonalnego filtra. Proponujemy jeden niepusty kod z listy do uzgodnienia. |

<a name="offer"></a>

#### Offer — oferta wypożyczenia

| Atrybut | Typ | Wymagany | Klucze | DO | Znaczenie i ograniczenia |
|---|---|---|---|---|---|
| `offer_id` | UUID | Tak | PK | — | Identyfikuje ofertę wybraną do zamówienia. |
| `film_id` | UUID | Tak | FK → Film.film_id | — | Wskazuje film. Po publikacji powiązanie jest stałe. |
| `description` | TEXT | Tak | — | — | Niepusty opis widoczny przy ofercie. Korekta opisu nie zmienia ceny. |
| `price` | DECIMAL(12,2) | Tak | — | — | Cena wypożyczenia większa od zera. Brak lub błąd ceny blokuje publikację. |
| `currency` | CHAR(3) | Tak | — | — | Waluta ceny. Trzy wielkie litery, kod z listy do uzgodnienia. |
| `status` | ENUM | Tak | — | — | `PUBLISHED` pozwala złożyć zamówienie, `WITHDRAWN` wyklucza nowe zamówienia. |

<a name="rental-order"></a>

#### RentalOrder — zamówienie wypożyczenia

| Atrybut | Typ | Wymagany | Klucze | DO | Znaczenie i ograniczenia |
|---|---|---|---|---|---|
| `order_id` | UUID | Tak | PK | P | Identyfikator zamówienia nadawany przez API. |
| `account_id` | UUID | Tak | FK → Account.account_id | P | Właściciel ustalony z sesji klienta. Po zapisie nie można zmienić właściciela. |
| `offer_id` | UUID | Tak | FK → Offer.offer_id | P | Wskazuje ofertę opublikowaną w chwili zapisu. Wybór pozostaje stały. |
| `amount` | DECIMAL(12,2) | Tak | — | P | Dodatnia należność równa zaakceptowanej cenie w chwili zapisu. Obowiązuje RI-01. |
| `currency` | CHAR(3) | Tak | — | P | Kod waluty z tej samej oferty i chwili co kwota. Obowiązuje RI-01. |
| `order_status` | ENUM | Tak | — | P | Stan rozliczenia. `UNPAID`, `PAYMENT_UNCONFIRMED` lub `PAID` zgodnie z tabelą wyników poniżej. |
| `request_key` | VARCHAR(128) | Tak | UK z account_id | P | Niepusty klucz ponowienia API-03. Zmiana oferty, kwoty lub waluty przy tym samym kluczu oznacza konflikt. |
| `created_at` | TIMESTAMPTZ | Tak | — | P | Czas utworzenia zamówienia. Ponowienie żądania nie zmienia tej wartości. |

<a name="payment"></a>

#### Payment — próba płatności

| Atrybut | Typ | Wymagany | Klucze | DO | Znaczenie i ograniczenia |
|---|---|---|---|---|---|
| `payment_id` | UUID | Tak | PK | P | Identyfikator próby przekazywany operatorowi jako referencja wypożyczalni. |
| `order_id` | UUID | Tak | FK → RentalOrder.order_id, UK warunkowy (RI-02) | P | Zamówienie rozliczane przez tę próbę. Kolejna dozwolona próba zachowuje to powiązanie. |
| `request_key` | VARCHAR(128) | Tak | UK z order_id | P | Niepusty klucz ponowienia API-04. Nowa próba wymaga nowego klucza. |
| `provider_transaction_id` | VARCHAR(128) | Po ustaleniu | UK dla wartości niepustych | P | Referencja jednego operatora. Do czasu jej poznania `NULL`, przy wyniku z API-11 obowiązkowa. Przypisujemy ją tylko raz. |
| `amount` | DECIMAL(12,2) | Tak | — | P | Dodatnia kwota zlecona operatorowi. Musi odpowiadać należności zamówienia. |
| `currency` | CHAR(3) | Tak | — | P | Waluta zlecenia. Musi być zgodna z walutą zamówienia. |
| `payment_status` | ENUM | Tak | — | P | Wynik próby. `PENDING`, `UNKNOWN`, `REJECTED` lub `CONFIRMED`. Ograniczenia dla zamówienia określa RI-02. |
| `created_at` | TIMESTAMPTZ | Tak | — | P | Czas rejestracji próby, nie wcześniejszy niż czas utworzenia zamówienia. |
| `confirmed_at` | TIMESTAMPTZ | Tylko dla CONFIRMED | — | P | Czas przyjęcia wiarygodnego potwierdzenia przez API, co najmniej `created_at`. W innych stanach `NULL`. |

<a name="rental"></a>

#### Rental — wypożyczenie

| Atrybut | Typ | Wymagany | Klucze | DO | Znaczenie i ograniczenia |
|---|---|---|---|---|---|
| `rental_id` | UUID | Tak | PK | P | Identyfikuje prawo klienta do filmu, również przed pierwszym odtworzeniem. |
| `order_id` | UUID | Tak | FK → RentalOrder.order_id, UK | P | Wskazuje jedno opłacone zamówienie. Najwyżej jedno prawo na zamówienie. |
| `granted_at` | TIMESTAMPTZ | Tak | — | P | Czas przyznania prawa, co najmniej `Payment.confirmed_at`. Różnica tych czasów służy do pomiaru [CEL-01](01_karta_projektu.md#cel-01). |
| `activated_at` | TIMESTAMPTZ | Od pierwszej zgody | — | P | Czas pierwszej udanej zgody na odtworzenie, co najmniej `granted_at`. Wcześniej `NULL`. |
| `expires_at` | TIMESTAMPTZ | Od pierwszej zgody | — | P | Wyłączna granica dostępu. Dokładnie 72 godziny po `activated_at`, wcześniej `NULL`. |

<a name="playback-session"></a>

#### PlaybackSession — sesja odtwarzania

| Atrybut | Typ | Wymagany | Klucze | DO | Znaczenie i ograniczenia |
|---|---|---|---|---|---|
| `playback_session_id` | UUID | Tak | PK | P | Identyfikuje jeden dopuszczony seans. Odmowa nie tworzy sesji. |
| `rental_id` | UUID | Tak | FK → Rental.rental_id | P | Prawo, z którego korzysta klient. Właściciela ustalamy przez zamówienie. |
| `request_key` | VARCHAR(128) | Tak | UK z rental_id | P | Niepusty klucz żądania rozpoczęcia seansu. Powtórzenie nie zajmuje kolejnego miejsca. |
| `started_at` | TIMESTAMPTZ | Tak | — | P | Chwila zgody na ten seans w przedziale `[activated_at, expires_at)`. |
| `ended_at` | TIMESTAMPTZ | Dla ENDED i EXPIRED | — | P | Czas zakończenia dostępu w seansie od `started_at` do `expires_at` włącznie. W pozostałych stanach `NULL`. |
| `status` | ENUM | Tak | — | P | `ACTIVE` oznacza trwający seans, `INTERRUPTED` przerwę do wyjaśnienia, `ENDED` zamknięcie, `EXPIRED` wygaśnięcie z końcem prawa. |

<a name="audit-event"></a>

#### AuditEvent — zdarzenie audytowe

| Atrybut | Typ | Wymagany | Klucze | DO | Znaczenie i ograniczenia |
|---|---|---|---|---|---|
| `event_id` | UUID | Tak | PK | P | Identyfikuje wpis w dzienniku. Zapisane zdarzenia nie są nadpisywane. |
| `account_id` | UUID | Dla działań użytkownika | FK → Account.account_id | P | Autor działania. Wymagany dla publikacji redaktora. Zdarzenie systemowe lub wynik od operatora może mieć `NULL`. |
| `event_type` | ENUM | Tak | — | P | Rodzaj zdarzenia i dziedzina zasobu. Proponowane wartości to `OFFER_PUBLISHED`, `PAYMENT_RESULT` i `SESSION_EXPIRED`. |
| `resource_id` | VARCHAR(36) | Tak | — | P | Tekst UUID odpowiednio oferty, próby płatności albo seansu. API sprawdza istnienie zasobu wskazanego przez typ. To odwołanie nie ma jednego FK. |
| `occurred_at` | TIMESTAMPTZ | Tak | — | P | Czas działania, np. publikacji widocznej we własnym dzienniku redaktora. |

W [PROC-03](02_wymagania.md#proc-03) nieopublikowane dane można przygotować poza tabelą ofert. W proponowanym wariancie dopiero poprawna publikacja tworzy ofertę. Kryterium duplikatu i planowany koniec dostępności pozostają otwarte. Dla [FR-14](02_wymagania.md#fr-14) API wybiera tylko własne wpisy redaktora typu `OFFER_PUBLISHED` i pobiera tytuł przez ofertę. Dane klientów i zdarzenia płatnicze są wyłączone z tego widoku.

### Wynik próby i stan zamówienia

| Wynik próby | Stan zamówienia bez wcześniej potwierdzonej zapłaty | Wypożyczenie |
|---|---|---|
| Brak próby | `UNPAID` · nieopłacone | Brak |
| `PENDING` · oczekiwanie na wynik lub `UNKNOWN` · brak rozstrzygnięcia | `PAYMENT_UNCONFIRMED` · bez potwierdzenia zapłaty | Brak |
| `REJECTED` · odrzucona | `UNPAID` · nieopłacone | Brak |
| `CONFIRMED` · potwierdzona | `PAID` · opłacone | Powstaje najwyżej jedno prawo. `activated_at` i `expires_at` mają początkowo wartość `null`. |

<a name="reguly-integralnosci"></a>

### Reguły integralności i granice transakcji

Poniższe mechanizmy to propozycja realizacji reguł biznesowych. Ograniczenia pojedynczego wiersza sprawdza baza. Warunki dotyczące kilku rekordów sprawdza API w transakcji zgodnie z [ADR-002](adr/ADR-002-model-danych.md). Przykłady w [matrycy](06_macierz_sledzenia.md#powiazania-ri) opisują oczekiwane wyniki przyszłych testów.

| Reguła | Warunek zapisu i skutek |
|---|---|
| <a name="ri-01"></a>RI-01 · [RB-01](02_wymagania.md#rb-01) | Przy tworzeniu zamówienia API blokuje ofertę i porównuje stan, cenę i walutę z zaakceptowanymi przez klienta. Przy zmianie warunków odrzuca zapis. Wyzwalacz w bazie odrzuca każdą późniejszą zmianę `RentalOrder.amount` lub `RentalOrder.currency`. |
| <a name="ri-02"></a>RI-02 · [RB-02](02_wymagania.md#rb-02) | Dla jednego zamówienia proponujemy unikalny indeks na `Payment.order_id` dla stanów `PENDING`, `UNKNOWN` i `CONFIRMED` łącznie. Tylko zweryfikowane potwierdzenie zgodne z próbą i należnością pozwala razem zapisać `CONFIRMED`, `PAID` i jedno `Rental`. Ani odmowa, ani brak wyniku nie dają prawa. Wynik nieznany wymaga wyjaśnienia przed kolejnym obciążeniem. |
| <a name="ri-03"></a>RI-03 · [RB-03](02_wymagania.md#rb-03) | Oba pola czasu muszą być puste (`NULL`) albo spełniać warunek `expires_at = activated_at + 72 h` przy obu wartościach podanych. Pierwsza udana zgoda na odtworzenie ustala obie wartości raz, w transakcji otwierającej seans. Warunek aktualizacji wymaga pustej pary. Zapłata i odmowa nie uruchamiają odliczania. |
| <a name="ri-04"></a>RI-04 · [RB-04](02_wymagania.md#rb-04) | Po aktywacji API sprawdza `teraz < expires_at` przy rozpoczęciu i kontynuacji. Zakończenie, przerwa i wznowienie nie zmieniają terminu. Dokładnie na granicy wygasa także dostęp w trwającym seansie, niezależnie od chwili aktualizacji jego statusu. |
| <a name="ri-05"></a>RI-05 · [RB-05](02_wymagania.md#rb-05) | W wariancie z limitem na konto API sprawdza miejsca i zapisuje seans pod wspólną blokadą konta dla wszystkich jego wypożyczeń. Ponowienie z tym samym kluczem nie tworzy seansu. Zamknięcie lub wygaśnięcie zwalnia miejsce. Dwa miejsca to propozycja. Liczenie urządzeń lub seansów i zwalnianie miejsca po zerwaniu połączenia wymagają decyzji. |
| <a name="ri-06"></a>RI-06 · [RB-06](02_wymagania.md#rb-06) | Proponujemy zmianę statusu oferty na `WITHDRAWN` i blokadę nowych zamówień. FK z `ON DELETE RESTRICT` chronią powiązaną historię przed usunięciem kaskadowym. Zachowanie opłaconych praw po wycofaniu oferty wymaga potwierdzenia przez zamawiającego. |

[API-09](#api-09) wylicza pozostały czas na podstawie terminu i zegara systemu. Stan rozliczenia zamówienia jest zapisywany wraz z wynikiem próby, aby odczyt historii nie wymagał odtwarzania kolejności wszystkich zdarzeń. Spójność obu zapisów wymaga kontroli przy każdej zmianie i po odtworzeniu bazy.

<a name="st-01"></a>

### ST-01 — Cykl życia wypożyczenia

W [PROC-01](02_wymagania.md#proc-01) pierwsze wiarygodne potwierdzenie zapłaty tworzy [Rental](#rental). Odrzucona lub niepotwierdzona płatność nie tworzy prawa, więc pozostaje poza diagramem. W [PROC-02](02_wymagania.md#proc-02) to samo prawo może obejmować kilka seansów.

```mermaid
stateDiagram-v2
    [*] --> OCZEKUJE_NA_AKTYWACJE : Przyznanie prawa po potwierdzeniu zapłaty
    OCZEKUJE_NA_AKTYWACJE --> AKTYWNE : Pierwsza udana zgoda na odtworzenie
    AKTYWNE --> WYGASLE : Osiągnięcie terminu wygaśnięcia
```

Stan wyliczamy z dat wypożyczenia. Dzięki temu [historia klienta](#api-09) i [kontrola dostępu](#seq-02) korzystają z tej samej granicy czasu.

| Stan prawa | Warunek | Skutek dla klienta |
|---|---|---|
| `OCZEKUJE_NA_AKTYWACJE` | Zapisano `granted_at`. Oba pola `activated_at` i `expires_at` mają wartość `NULL`. | Odmowa pozostawia oba pola puste. Klient może ponowić próbę. |
| `AKTYWNE` | Od `activated_at` włącznie do `expires_at = activated_at + 72 h` wyłącznie. | Można wznowić film po ponownej kontroli dostępu. Zatrzymanie lub przerwanie seansu nie wstrzymuje zegara. |
| `WYGASLE` | Bieżący czas UTC jest równy `expires_at` lub późniejszy. | Kończy się także dostęp w trwającym seansie. W historii pozostaje pierwotny termin i zero sekund do końca. |

Powtórne potwierdzenie tej samej płatności nie tworzy drugiego prawa ani nie zmienia dat. Przebieg od zapłaty do ostatniej sekundy pokazuje [przykład w matrycy](06_macierz_sledzenia.md#granica-czasu). Powiązania obejmują [FR-04](02_wymagania.md#fr-04), [FR-05](02_wymagania.md#fr-05), [FR-08](02_wymagania.md#fr-08), [FR-09](02_wymagania.md#fr-09) i [RI-02–04](#ri-02).

## 4.2. Projekt przepływów danych — diagramy sekwencji

<a name="seq-01"></a>

### SEQ-01 — Zamówienie i potwierdzenie płatności

```mermaid
sequenceDiagram
    autonumber
    actor K as Klient
    participant W as Web
    participant A as API
    participant D as Baza danych
    participant P as Operator płatności

    K->>W: Potwierdza zamówienie wybranej oferty
    W->>A: API-03 POST /api/v1/orders
    A->>A: Sprawdza sesję i rolę
    alt Brak uprawnienia lub zmiana ceny oferty
        A-->>W: 401, 403 lub 409 — brak zamówienia
        W-->>K: Informacja o odmowie lub prośba o akceptację nowej ceny
    else Oferta dostępna i warunki zgodne
        A->>D: Zapisuje nieopłacone zamówienie
        A-->>W: 201 — order_id i kwota
        K->>W: Zleca płatność za własne zamówienie
        W->>A: API-04 POST /api/v1/orders/{id}/payments
        A->>D: Sprawdza właściciela, klucz ponowienia i stan zamówienia
        alt Właściciel ponawia żądanie z tym samym kluczem
            A-->>W: 200 — bieżący stan tej samej próby
        else Brak dostępu lub nowa próba niedozwolona
            A-->>W: 403, 404 lub 409 — bez nowego zlecenia
        else Dozwolona nowa próba
            A->>D: Zapisuje PENDING i PAYMENT_UNCONFIRMED
            A->>P: Zleca płatność z payment_id, kwotą i walutą
            alt Operator przyjął zlecenie
                P-->>A: Referencja i dane do kontynuacji
                A->>D: Uzupełnia zgodną referencję, zachowuje wynik
            else Brak odpowiedzi na zlecenie
                A->>D: Zmienia PENDING na UNKNOWN, o ile próba nadal czeka
            end
            A-->>W: 202 — payment_id i bieżący stan próby
        end
        loop Każde powiadomienie lub kontrola zaległej próby
            alt Powiadomienie operatora
                P->>A: API-11 POST /api/v1/payment-events
                A->>A: Sprawdza źródło, uprawnienie i pola
            else Kontrola po restarcie lub w kolejnym cyklu
                A->>D: Wybiera UNKNOWN i zaległe PENDING
                A->>P: Pyta o stan tej samej próby po jej referencji
                opt Operator odpowiada na zapytanie
                    P-->>A: Wynik końcowy lub informacja o braku rozstrzygnięcia
                end
            end
            alt Nieprawidłowe wywołanie API-11
                A-->>P: 400, 401, 403 lub 404 — brak zapisu
            else Kontrola bez wiarygodnego rozstrzygnięcia
                A->>D: Po upływie czasu zmienia tylko PENDING na UNKNOWN
                A->>A: Planuje odczyt lub zgłasza sprawę do wyjaśnienia
            else Wiarygodny wynik końcowy z dowolnego źródła
                A->>D: Blokuje zamówienie, potem próbę i odczytuje stan
                alt Błędna kwota, waluta, referencja lub sprzeczny wynik
                    A->>D: Kończy transakcję bez zmian
                    A->>A: Zgłasza rozbieżność do wyjaśnienia
                else Identyczny wynik już zapisany
                    A->>D: Kończy bez zmiany wypożyczenia i dat
                else Pierwsze zgodne potwierdzenie
                    A->>D: Zapisuje razem CONFIRMED, PAID i jedno wypożyczenie
                else Pierwsza zgodna odmowa
                    A->>D: Zapisuje REJECTED i UNPAID bez prawa
                end
                opt Błąd zapisu przed zatwierdzeniem
                    A->>D: Wycofuje całą transakcję
                end
                opt Odpowiedź na powiadomienie API-11
                    A-->>P: 204 po zapisie lub dla kopii, 409 przy konflikcie, 503 po wycofaniu
                end
            end
        end
        W->>A: API-09 GET /api/v1/orders
        A->>D: Pobiera tylko zamówienia klienta z wynikami i prawami
        A-->>W: 200 — historia własnych zamówień
        W-->>K: Stan zapłaty i okres dostępu, jeśli został ustalony
    end
```

**Zakres.** [PROC-01](02_wymagania.md#proc-01) obejmuje złożenie zamówienia ([FR-03](02_wymagania.md#fr-03)), płatność ([FR-04](02_wymagania.md#fr-04)) i odczyt stanu ([FR-09](02_wymagania.md#fr-09)). Pętla pokazuje pracę modułu Płatność w [API](03_architektura.md#c4-02) niezależną od przeglądarki. Klient może odczytać historię w każdej chwili, również przed pierwszym wynikiem. Powrót z bramki nie potwierdza zapłaty.

**Ponowienie.** W [API-04](#api-04) sprawdzenie klucza i rejestracja nowej próby odbywają się pod blokadą zamówienia. Jeśli powiadomienie dotarło przed odpowiedzią na zlecenie, zwracamy zapisany wynik. Nowy klucz przy `PENDING` lub `UNKNOWN` oznacza `409`. Przy tym samym kluczu klient dostaje stan poprzedniej próby bez ponownego zlecenia.

**Przykład po awarii.** Operator potwierdził płatność podczas przerwy w działaniu API. Po restarcie zadanie z [ADR-004](adr/ADR-004-platnosci.md) znajduje zaległą próbę w bazie i odczytuje wynik u operatora. Jeżeli w tym samym czasie dotrze powiadomienie, pierwsza zatwierdzona transakcja przyznaje prawo. Druga po uzyskaniu blokady rozpoznaje kopię. W [API-09](#api-09) widać jedno wypożyczenie. Dopiero pierwsza udana zgoda w [SEQ-02](#seq-02) rozpoczyna 72 godziny.

<a name="seq-02"></a>

### SEQ-02 — Kontrola dostępu do filmu

W [PROC-02](02_wymagania.md#proc-02) API podejmuje decyzję o dostępie, a dostawca przekazuje film bezpośrednio do Web zgodnie z [C4-02](03_architektura.md#c4-02). Proponujemy zapytać dostawcę o gotowość przed wydaniem zgody. To wywołanie odbywa się poza transakcją bazy i samo nie daje dostępu.

```mermaid
sequenceDiagram
    autonumber
    actor K as Klient
    participant W as Web
    participant A as API
    participant D as Baza danych
    participant P as Dostawca odtwarzania

    K->>W: Wybiera film z własnej historii
    W->>A: Żąda odtworzenia dla rental_id i request_key
    A->>A: Sprawdza sesję i rolę klienta
    break Brak sesji lub roli klienta
        A-->>W: Odmowa przed odczytem historii
    end
    A->>D: Sprawdza prawo klienta i klucz żądania
    D-->>A: Prawo, daty i wynik wcześniejszej próby albo brak prawa
    alt Brak własnego prawa do filmu
        A-->>W: Odmowa bez otwarcia seansu
    else Termin już upłynął
        A-->>W: Odmowa wznowienia
    else Powtórzenie zapisanego żądania
        A-->>W: Stan pierwotnego seansu bez nowej zgody
    else Nowe żądanie dla ważnego prawa
        A->>P: Czy można przygotować odtwarzanie filmu?
        alt Odmowa dostawcy lub brak odpowiedzi
            A->>A: Rozpoznaje odmowę lub upływ czasu oczekiwania
            A-->>W: Brak zgody, bez zapisu dat i zajęcia miejsca
        else Dostawca gotowy
            P-->>A: Potwierdzenie gotowości
            A->>D: Rozpoczyna transakcję, blokuje konto i wypożyczenie
            D-->>A: Aktualne prawo, daty i seanse konta
            A->>A: Sprawdza właściciela, czas UTC i klucz żądania
            alt Utrata prawa lub upływ terminu w trakcie kontroli
                A->>D: Wycofuje transakcję
                A-->>W: Odmowa dostępu
            else Inne żądanie zdążyło zapisać ten sam klucz
                A->>D: Kończy transakcję bez zmian
                A-->>W: Zwraca stan istniejącego seansu
            else Osiągnięty limit seansów konta
                A->>D: Wycofuje transakcję
                A-->>W: Brak miejsca, daty pozostają bez zmian
            else Nowe żądanie i wolne miejsce
                opt Pierwsza zgoda w tym wypożyczeniu
                    A->>D: Ustawia początek i koniec za 72 godziny
                end
                A->>D: Zapisuje seans i zatwierdza całość
                break Błąd zapisu
                    D-->>A: Wycofano całą transakcję
                    A-->>W: Brak zgody i nowego seansu
                end
                D-->>A: Identyfikator seansu i wiążący expires_at
                A->>P: Przekazuje zgodę ważną do expires_at
                A-->>W: Zwraca seans i termin
                P-->>W: Przesyła film w granicach zgody
                W-->>K: Odtwarza film i pokazuje termin
                opt Żądanie kontynuacji
                    W->>A: Prosi o odnowienie zgody dla seansu
                    A->>D: Sprawdza właściciela, seans i termin
                    alt Własny aktywny seans przed terminem
                        A->>P: Potwierdza dostęp najwyżej do expires_at
                        A-->>W: Zwraca pierwotny termin
                    else Warunki niespełnione
                        A-->>W: Odmawia kontynuacji
                    end
                end
                alt Klient kończy seans
                    W->>A: Zgłasza zakończenie
                    A->>P: Kończy dostęp dla seansu
                    A->>D: Zapisuje ENDED i zwalnia miejsce
                else Upływa termin wypożyczenia
                    P-->>W: Kończy transmisję w chwili expires_at
                    A->>D: Zapisuje EXPIRED i zwalnia miejsce
                else Połączenie zostaje zerwane
                    Note over A,P: Sygnał przerwania i zwolnienie miejsca do uzgodnienia
                end
            end
        end
    end
```

**Pierwsza zgoda.** W wariancie z [ADR-002](adr/ADR-002-model-danych.md) zatwierdzenie transakcji utrwala zgodę, zajęcie miejsca i obie daty razem. Błąd zapisu wycofuje całość. API przekazuje zgodę dopiero po zatwierdzeniu. Jeżeli w tym czasie inna próba już aktywowała prawo, kolejny seans korzysta z jej terminu. Przy jednym wolnym miejscu tylko jedno nowe żądanie może je zająć.

**Wznowienie i koniec.** [RI-05](#ri-05) przewiduje wspólny limit dla wszystkich wypożyczeń na koncie. Znany klucz nie otwiera ponownie zamkniętego seansu. Nowy seans wymaga wolnego miejsca. Odnowienie zgody dla trwającego seansu wymaga pozytywnej kontroli właściciela, stanu i czasu. Od chwili wygaśnięcia API odmawia kontynuacji nawet wtedy, gdy zapis stanu `EXPIRED` jest opóźniony.

**Do uzgodnienia.** Trzeba potwierdzić możliwość wstępnej kontroli gotowości i przerwania transmisji dokładnie na granicy czasu. Awaria po wydaniu zgody wymaga uzgodnienia sposobu odzyskania seansu z dostawcą. W proponowanym modelu zachowujemy zapisany termin. Liczenie seansów lub urządzeń, wielkość limitu, wykrycie przerwy i chwila zwolnienia miejsca po zerwaniu połączenia pozostają otwarte.

Powiązania obejmują [FR-05](02_wymagania.md#fr-05), [FR-08](02_wymagania.md#fr-08), [ST-01](#st-01), [RI-03–05](#ri-03) i [przypadki kontrolne](06_macierz_sledzenia.md#powiazania-sekwencji).

<a name="seq-03"></a>

### SEQ-03 — Zapis i publikacja oferty

W [PROC-03](02_wymagania.md#proc-03) redaktor loguje się zgodnie z [FR-02](02_wymagania.md#fr-02). Przy publikacji API ponownie sprawdza jego uprawnienia. Uczestnicy odpowiadają [C4-02](03_architektura.md#c4-02). Kody odpowiedzi i sposób wykrywania konfliktów są propozycją.

```mermaid
sequenceDiagram
    autonumber
    actor R as Redaktor katalogu
    participant W as Web
    participant A as API
    participant D as Baza danych

    R->>W: Wybiera film lub podaje dane nowego filmu
    R->>W: Zatwierdza opis, cenę i walutę
    W->>A: Przesyła film_id lub dane filmu wraz z ofertą
    A->>A: Sprawdza sesję, rolę i poprawność danych
    alt Brak sesji lub uprawnienia do publikacji
        A-->>W: 401 lub 403 — odmowa przed zapisem
    else Brak ceny, błędna cena lub opis
        A-->>W: 422 — wskazanie pól do poprawy
    else Redaktor uprawniony i dane poprawne
        A->>D: Rozpoczyna transakcję, sprawdza film i wersję ceny
        alt Duplikat lub konflikt z aktualnymi warunkami
            A->>D: Wycofuje transakcję
            A-->>W: 409 — trzeba odświeżyć dane
        else Można opublikować ofertę
            opt Nowy film
                A->>D: Dodaje Film i pobiera film_id
            end
            A->>D: Zapisuje Offer z opisem, ceną, walutą i stanem PUBLISHED
            A->>D: Rejestruje OFFER_PUBLISHED dla redaktora i oferty
            alt Konflikt zapisu lub błąd dowolnej operacji
                A->>D: Wycofuje całą transakcję
                A-->>W: 409 przy konflikcie lub błąd zapisu
            else Wszystkie operacje udane
                A->>D: Zatwierdza całą transakcję
                D-->>A: Potwierdza publikację
                A-->>W: 201 — identyfikator opublikowanej oferty
            end
        end
    end
    W-->>R: Pokazuje wynik publikacji lub przyczynę odmowy
```

**Spójność zapisu.** Dla istniejącego filmu API sprawdza wskazany `film_id`. Dla nowego filmu włącza jego utworzenie do tej samej transakcji co [Offer](#offer) i [AuditEvent](#audit-event). Pierwszy błąd przerywa dalsze operacje. Nawet przy awarii zapisu zdarzenia w katalogu nie pozostaje nowy film ani częściowa oferta. Widok własnego dziennika pozostaje opcjonalny ([FR-14](02_wymagania.md#fr-14)).

**Konflikt ceny.** Jeśli formularz opiera się na wcześniejszej cenie, proponujemy porównać jej wersję z bieżącą przy zapisie. Równoległe publikacje wymagają ponownej kontroli konfliktu w bazie. Kryterium duplikatu, sposób wersjonowania ceny i osoba zatwierdzająca cenę pozostają do uzgodnienia. Cena wcześniejszego zamówienia podlega [RI-01](#ri-01).

Powiązania obejmują [FR-02](02_wymagania.md#fr-02), [FR-07](02_wymagania.md#fr-07) i [przypadki kontrolne](06_macierz_sledzenia.md#powiazania-sekwencji).

## 4.3. Specyfikacja interfejsów komunikacyjnych (API)

<a name="kontrakty-api"></a>

### Zestawienie operacji

**Propozycja do uzgodnienia.** Web korzysta z HTTPS i JSON w UTF-8. Czasy podajemy w UTC (ISO 8601), identyfikatory zasobów jako UUID, kwoty jako ciągi dziesiętne z dwiema cyframi po kropce. Typy i zakresy pól określa [słownik danych](#slownik-danych). Kody HTTP i formaty komunikatów są propozycjami. [Matryca](06_macierz_sledzenia.md#powiazania-dane-api) łączy operacje z kryteriami akceptacji.

| ID | Metoda i ścieżka | Operacja i zakres danych | Rola | FR | Kody HTTP |
|---|---|---|---|---|---|
| [API-01](#api-01) | `GET /api/v1/films` | Wyszukanie opublikowanych ofert | Każdy, także gość | [FR-01](02_wymagania.md#fr-01) | 200, 400 |
| [API-02](#api-02) | `POST /api/v1/sessions` | Logowanie na własne konto | Gość logujący się jako klient lub redaktor | [FR-02](02_wymagania.md#fr-02) | 201, 202, 400, 401, 403, 429, 503 |
| [API-03](#api-03) | `POST /api/v1/orders` | Zamówienie dla bieżącego konta | Klient | [FR-03](02_wymagania.md#fr-03) | 200, 201, 400, 401, 403, 404, 409, 503 |
| [API-04](#api-04) | `POST /api/v1/orders/{id}/payments` | Płatność za własne zamówienie | Klient | [FR-04](02_wymagania.md#fr-04) | 200, 202, 400, 401, 403, 404, 409, 503 |
| [API-05](#api-05) | `POST /api/v1/rentals/{id}/playbacks` | Seans z własnego wypożyczenia | Klient | [FR-05](02_wymagania.md#fr-05), [FR-08](02_wymagania.md#fr-08) | 200, 201, 400, 401, 403, 404, 409, 503 |
| [API-06](#api-06) | `POST /api/v1/accounts` | Rejestracja konta klienta | Gość | [FR-06](02_wymagania.md#fr-06) | 201, 400, 403, 409, 422, 503 |
| [API-07](#api-07) | `POST /api/v1/offers` | Publikacja w katalogu | Redaktor katalogu | [FR-07](02_wymagania.md#fr-07) | 201, 400, 401, 403, 404, 409, 422, 503 |
| [API-08](#api-08) | `DELETE /api/v1/playbacks/{id}` | Zakończenie własnego seansu | Klient | [FR-08](02_wymagania.md#fr-08) | 204, 400, 401, 403, 404, 409, 503 |
| [API-09](#api-09) | `GET /api/v1/orders` | Własna historia i stan zamówienia | Klient | [FR-09](02_wymagania.md#fr-09) | 200, 400, 401, 403, 404, 503 |
| [API-10](#api-10) | `DELETE /api/v1/sessions/current` | Wylogowanie z bieżącej sesji | Klient lub redaktor | [FR-02](02_wymagania.md#fr-02) | 204, 401, 403, 503 |
| [API-11](#api-11) | `POST /api/v1/payment-events` | Wynik własnej transakcji operatora | Operator płatności | [FR-04](02_wymagania.md#fr-04) | 204, 400, 401, 403, 404, 409, 503 |
| [API-12](#api-12) | `PATCH /api/v1/playbacks/{id}` | Kontynuacja własnego seansu | Klient | [FR-05](02_wymagania.md#fr-05), [FR-08](02_wymagania.md#fr-08) | 200, 400, 401, 403, 404, 409, 503 |

### Wspólne zasady

- **Sesja.** Zgodnie z [§5.1](05_bezpieczenstwo_eksploatacja.md#sesja-logowania) przeglądarka przesyła ciasteczko sesji logowania. Przy zmianach stanu z Web proponujemy przesyłać wymagany token CSRF w nagłówku `X-CSRF-Token`. API-11 ma odrębne uwierzytelnienie operatora. Pozostałe operacje bez wskazanej integracji obsługują moduły Fanta.
- **Dostęp.** API sprawdza sesję, aktualny stan konta i rolę przed odczytem chronionych danych. Porównuje identyfikator konta z sesji z `RentalOrder.account_id`, także przez powiązania `PlaybackSession → Rental → RentalOrder`. Klient nie podaje właściciela ani terminu. Parametr `{id}` zawsze wskazuje zasób w ścieżce.
- **Odmowa.** `401` oznacza brak ważnego uwierzytelnienia, `403` brak uprawnień lub błędny token CSRF. Dla cudzego i nieistniejącego zasobu klienta zwracamy identyczne `404`. Dopiero po sprawdzeniu dostępu `409` sygnalizuje konflikt z bieżącym stanem. `400` oznacza błąd formatu, `422` naruszenie wskazanej reguły walidacji, `503` przejściową niedostępność, np. rejestru sesji. Błąd zawiera tekstowe `code` i `message`. Poniższy przykład dotyczy zamówienia spoza konta w API-04 i API-09.

```json
{"code": "ORDER_NOT_FOUND", "message": "Nie znaleziono zamówienia."}
```

- **Ponowienia.** W API-03, API-04 i API-05 nagłówek `Idempotency-Key` odpowiada polu `request_key` (1–128 znaków). Klucz identyfikujemy odpowiednio w obrębie konta, zamówienia i wypożyczenia. W API-03 i API-04 po kontroli dostępu sprawdzamy powtórzenie przed oceną warunków nowej operacji. Ten sam klucz nie oznacza zgody klienta na nowe warunki. W API-05 najpierw sprawdzamy także wygaśnięcie prawa.
- **Pola wyliczane.** `expires_at` wyliczamy raz i zapisujemy przy pierwszej udanej zgodzie. Stan prawa z [ST-01](#st-01) i `remaining_seconds` w API-09 wynikają z dat i bieżącego czasu. `order_status` i `payment_status` są zapisane w bazie. `items` i `rental` grupują dane odpowiedzi. Hasło, dane wyzwania, `price_version`, polecenie `action` i adresy od dostawców należą do komunikatów, poza modelem biznesowym ERD-01.

<a name="api-01"></a>

### API-01 — Wyszukaj film

- **Wejście.** Gość, klient lub redaktor podaje niepusty parametr zapytania `title` (do 255 znaków), bez ciała. API przeszukuje [Film](#film) i zwraca wyłącznie powiązane oferty `PUBLISHED`.
- **Sukces.** `200` i obiekt z tablicą `items`. Każdy wpis zawiera `film_id`, `title`, `offer_id`, `description`, `price` i `currency` jednej oferty. Brak wyników daje pustą tablicę. Web zastępuje poprzednie wyniki i informuje o braku ofert.
- **Błędy.** `400` brak lub niepoprawny format tytułu.

```json
{
  "items": [
    {
      "film_id": "10000000-0000-4000-8000-000000000001",
      "title": "Północny brzeg",
      "offer_id": "20000000-0000-4000-8000-000000000002",
      "description": "Podróż wzdłuż wybrzeża.",
      "price": "12.00",
      "currency": "PLN"
    }
  ]
}
```

<a name="api-02"></a>

### API-02 — Zaloguj się

- **Wejście.** W publicznym formularzu użytkownik podaje `login` i `password`. Moduł Konto weryfikuje poświadczenia i sprawdza, czy konto ma status `ACTIVE`. Rolę odczytuje z [Account](#account).
- **Redaktor.** Po sprawdzeniu hasła `202` zwraca `challenge_id` i `public_key` (opcje wyzwania WebAuthn), bez sesji. Web wysyła na ten sam adres `challenge_id` i `assertion` (odpowiedź klucza). API sprawdza ważność, jednorazowość i powiązanie wyzwania z próbą logowania. Obowiązuje propozycja [ADR-003](adr/ADR-003-logowanie.md).
- **Sukces.** Po sprawdzeniu wszystkich składników API ustawia nowe ciasteczko sesji i zwraca `201` z polami `account_id` i `role`. Klient pobiera historię osobno przez [API-09](#api-09).
- **Błędy.** `400` błędna struktura. `401` wspólna odmowa przy błędnych danych, blokadzie konta lub nieważnym potwierdzeniu. Bez drugiego składnika redaktor nie uzyska sesji. `403` błąd CSRF, `429` zbyt wiele prób, `503` brak dostępu do rejestru.

```json
{"account_id": "30000000-0000-4000-8000-000000000003", "role": "CUSTOMER"}
```

<a name="api-03"></a>

### API-03 — Złóż zamówienie

- **Wejście.** `offer_id`, `amount` i `currency` zaakceptowane przez klienta oraz nagłówek `Idempotency-Key`. API porównuje warunki z opublikowaną ofertą. Dane klienta pochodzą z sesji.
- **Sukces.** `201 Created` zwraca `order_id`, `offer_id`, `amount`, `currency`, `order_status: UNPAID` i `created_at`. Powtórzenie tego samego żądania z tym samym kluczem zwraca istniejące zamówienie (`200 OK`), bez drugiego zapisu.
- **Błędy.** `400` brak lub zły format pól lub klucza. `401` brak ważnej sesji. `403` rola inna niż klient. `404` oferta niedostępna. `409` zmiana warunków lub użycie klucza z innymi danymi.
- **Dostęp i zapis.** Klient zamawia dla siebie. [RI-01](#ri-01) chroni zaakceptowaną cenę. `503` przy niedostępności rejestru sesji lub błędzie zapisu. Web pokazuje tytuł wybranej oferty z API-01 i zapisaną kwotę. Po ponownym otwarciu pobiera podsumowanie przez API-09. Płatność wymaga osobnego żądania [API-04](#api-04).

Żądanie dla wyniku z API-01 i odpowiedź `201`

```json
{"offer_id": "20000000-0000-4000-8000-000000000002", "amount": "12.00", "currency": "PLN"}
```

```json
{
  "order_id": "40000000-0000-4000-8000-000000000004",
  "offer_id": "20000000-0000-4000-8000-000000000002",
  "amount": "12.00",
  "currency": "PLN",
  "order_status": "UNPAID",
  "created_at": "2027-01-04T17:58:00Z"
}
```

<a name="api-04"></a>

### API-04 — Zleć płatność za zamówienie

- **Wejście.** `{id}` identyfikuje `order_id`. Nagłówek `Idempotency-Key`. Żądanie nie ma ciała. Należność API pobiera z zamówienia.
- **Sukces.** `202 Accepted` zwraca `payment_id`, `order_id`, `payment_status` i `checkout_url` lub `null`, gdy nie otrzymano adresu. Odpowiedź oznacza zarejestrowanie próby. Powtórzenie z tym samym kluczem zwraca tę samą próbę z bieżącym stanem (`200 OK`) bez ponownego zlecenia.
- **Błędy.** `400` błędny identyfikator lub klucz. `401` brak ważnej sesji. `403` niewłaściwa rola. `404` zamówienie nie istnieje w zbiorze klienta. `409` zamówienie opłacone, wcześniejsza próba nadal nierozstrzygnięta lub nowa próba niedozwolona. Nowa dozwolona próba ma nowy klucz i ten sam `order_id`. Sprawdzenie stanu i rejestrację próby trzeba wykonać atomowo przed wywołaniem operatora.
- **Operator płatności.** Tylko właściciel może zlecić płatność. `503` przy niedostępnym rejestrze sesji lub niemożności zapisania próby przed zleceniem. API przesyła `payment_id`, `amount` i `currency` zgodnie z [SEQ-01](#seq-01). `checkout_url` pochodzi od operatora. Po upływie czasu oczekiwania na odpowiedź API zmienia tylko `PENDING` na `UNKNOWN`. Odczyt lub [API-11](#api-11) może rozstrzygnąć próbę. Powrót z bramki nie daje prawa do filmu.

Przykład odpowiedzi `202` po utracie odpowiedzi operatora

```json
{
  "payment_id": "50000000-0000-4000-8000-000000000005",
  "order_id": "40000000-0000-4000-8000-000000000004",
  "payment_status": "UNKNOWN",
  "checkout_url": null
}
```

<a name="api-05"></a>

### API-05 — Rozpocznij seans

- **Wejście.** Klient przekazuje `rental_id` w ścieżce i `Idempotency-Key`, bez ciała. Wymagane jest własne wypożyczenie [Rental](#rental) z opłaconego zamówienia. Jeśli `rental` w API-09 jest `null`, Web pokazuje brak potwierdzonej zapłaty i nie wysyła żądania z `order_id` zamiast `rental_id`.
- **Przebieg.** Po sprawdzeniu prawa, terminu i klucza API pyta [dostawcę](#dostawca-odtwarzania) o gotowość. Następnie blokuje konto i wypożyczenie, ponownie sprawdza właściciela, termin, klucz i dostępność miejsca zgodnie z [SEQ-02](#seq-02).
- **Sukces.** `201` zwraca `playback_session_id`, `rental_id`, `status`, `started_at`, `activated_at` i `expires_at`. Pierwsza udana zgoda zapisuje `activated_at = started_at`, `expires_at = activated_at + 72 h` i seans w jednej transakcji. Kolejny seans ma własny `started_at` i pierwotny termin. Przy ważnym prawie znany klucz daje `200` z tymi samymi polami i bieżącym stanem pierwotnego seansu, bez nowej zgody ani zajęcia miejsca.
- **Błędy.** `400` błędny identyfikator lub klucz, `401` brak sesji, `403` niewłaściwa rola lub wygaśnięcie prawa (`RENTAL_EXPIRED`), `404` brak własnego wypożyczenia, `409` brak miejsca. `503` niedostępność rejestru, brak gotowości dostawcy, brak odpowiedzi dostawcy lub wycofanie zapisu. Odmowa przed pierwszą zgodą nie zajmuje miejsca i pozostawia obie daty puste.
- **Awaria po zatwierdzeniu zgody.** Gdy dostawca nie potwierdzi uruchomienia transmisji po zapisie, proponujemy `503` z kodem `PLAYBACK_DELIVERY_UNKNOWN`. Zapisany seans i obie daty pozostają w mocy. Web ponawia żądanie z tym samym kluczem, aby odczytać stan bez zajmowania drugiego miejsca. Sposób odzyskania transmisji wymaga uzgodnienia.

```json
{
  "playback_session_id": "70000000-0000-4000-8000-000000000007",
  "rental_id": "60000000-0000-4000-8000-000000000006",
  "status": "ACTIVE",
  "started_at": "2027-01-05T20:00:00Z",
  "activated_at": "2027-01-05T20:00:00Z",
  "expires_at": "2027-01-08T20:00:00Z"
}
```

<a name="api-06"></a>

### API-06 — Załóż konto klienta

- **Wejście.** Tylko gość. Wymagane `login` i `password` zgodne z [§5.1](05_bezpieczenstwo_eksploatacja.md#sesja-logowania). Moduł Konto sprawdza unikalność znormalizowanego loginu przy zapisie.
- **Sukces.** `201` zwraca nowe `account_id`, `role` i `status`. Konto wymaga osobnego logowania. API nie zwraca hasła ani jego skrótu.
- **Błędy.** `400` błędna struktura, `403` aktywna sesja, próba samodzielnego nadania roli lub błąd CSRF, `409` zajęty login bez dostępu do istniejącego konta, `422` login lub hasło niespełniające wymagań, `503` niedostępność rejestru lub błąd zapisu.

```json
{"account_id": "30000000-0000-4000-8000-000000000003", "role": "CUSTOMER", "status": "ACTIVE"}
```

<a name="api-07"></a>

### API-07 — Opublikuj ofertę

- **Dostęp.** API sprawdza bieżącą rolę `EDITOR` i potwierdzenie obu składników w sesji. Redaktor działa w katalogu. Autora wpisu `OFFER_PUBLISHED` API ustala z sesji.
- **Wejście.** Dokładnie jedno z pól — `film_id` istniejącego filmu albo obiekt `film` z wymaganym `title` i opcjonalnymi `release_year`, `genre`. W obu wariantach wymagamy niepustego `description`, dodatniej `price` i `currency`. Gdy formularz korzysta z wcześniejszej ceny, proponujemy przesyłać `price_version` do porównania z bieżącą wersją.
- **Sukces.** `201` zwraca `offer_id`, `film_id` i `status: PUBLISHED`. Jak w [SEQ-03](#seq-03), zapis nowego filmu, oferty i zdarzenia jest atomowy. Oferta staje się widoczna w API-01.
- **Błędy.** `400` błędna struktura lub wybór obu wariantów filmu, `401` brak sesji, `403` brak uprawnień lub potwierdzenia drugiego składnika, `404` nieznany film, `409` duplikat lub konflikt wersji ceny, `422` brak lub błąd ceny, waluty, opisu albo danych filmu, `503` awaria rejestru lub zapisu. Błąd nie pozostawia częściowej publikacji.

Żądanie dla nowego filmu i odpowiedź `201`

```json
{
  "film": {
    "title": "Latarnia"
  },
  "description": "Opowieść o samotnym latarniku.",
  "price": "9.00",
  "currency": "PLN"
}
```

```json
{
  "offer_id": "20000000-0000-4000-8000-000000000012",
  "film_id": "10000000-0000-4000-8000-000000000011",
  "status": "PUBLISHED"
}
```

<a name="api-08"></a>

### API-08 — Zakończ seans przed terminem

- **Wejście.** Klient wskazuje w ścieżce własny `playback_session_id`, bez ciała. API sprawdza właściciela przez wypożyczenie i zamówienie.
- **Sukces.** Po zakończeniu dostępu u [dostawcy](#dostawca-odtwarzania) API zapisuje `ENDED` oraz `ended_at` i zwalnia miejsce. `204` bez ciała także przy ponowieniu dla `ENDED` lub `EXPIRED`. Historia pozostaje w bazie. Operacja nie wylogowuje klienta i nie zmienia dat wypożyczenia.
- **Wygaśnięcie.** W chwili `expires_at` dostęp ustaje automatycznie, także bez wywołania API-08. Przy wygaśnięciu trwającego seansu obowiązuje `EXPIRED` i `ended_at = expires_at`. Miejsce zwalnia się raz. Opóźnienie zapisu nie przedłuża dostępu.
- **Błędy.** `400` błędny identyfikator, `401` brak sesji, `403` niewłaściwa rola, `404` brak własnego seansu. Dla `INTERRUPTED` proponujemy `409` do wyjaśnienia stanu. `503` awaria rejestru, zapisu lub brak potwierdzenia zatrzymania u dostawcy. Nie potwierdzamy wtedy wcześniejszego zwolnienia miejsca.

<a name="api-09"></a>

### API-09 — Odczytaj własną historię

- **Wejście.** Bez ciała. Opcjonalny filtr `order_id` zawęża wynik w obrębie konta z sesji. Brak filtra oznacza listę własnych zamówień.
- **Sukces.** `200 OK` zwraca obiekt z tablicą `items`. Każdy element zawiera `order_id`, `title`, `amount`, `currency`, `order_status`, `payment_status` (`null` przed pierwszą próbą) oraz `rental` (`null`, gdy nie przyznano prawa). Przy rozliczonym zamówieniu widoczny jest wynik potwierdzonej próby. Przy nierozliczonym — wynik ostatniej zarejestrowanej próby.
- **Dostęp.** `rental` zawiera `rental_id`, `granted_at`, `activated_at`, `expires_at` i wyliczone po stronie API `remaining_seconds`. Do pierwszej zgody pola `activated_at`, `expires_at` i `remaining_seconds` mają wartość `null`. Od chwili wygaśnięcia pozostały czas wynosi `0`.
- **Błędy.** `400` zły format filtra. `401` brak ważnej sesji. `403` niewłaściwa rola. `404` wskazanego zamówienia nie znaleziono w zbiorze konta. Lista bez zamówień zwraca `200` i puste `items`.
- **Odczyt.** API pobiera dane klienta z bazy Fanta zgodnie z [SEQ-01](#seq-01). Przy niedostępnym rejestrze sesji API zwraca `503`. Odczyt nie odpytuje operatora ani dostawcy i nie uruchamia seansu.
- **Obliczenie.** Po aktywacji proponujemy `remaining_seconds = max(0, ceil((expires_at − teraz) w sekundach))`. Do decyzji o dostępie służy dokładne porównanie czasu UTC z terminem. Odczyt w piątek o 18:00 UTC dla przykładu z API-05 daje 7200 sekund.

```json
{
  "items": [
    {
      "order_id": "40000000-0000-4000-8000-000000000004",
      "title": "Północny brzeg",
      "amount": "12.00",
      "currency": "PLN",
      "order_status": "PAID",
      "payment_status": "CONFIRMED",
      "rental": {
        "rental_id": "60000000-0000-4000-8000-000000000006",
        "granted_at": "2027-01-04T18:00:00Z",
        "activated_at": "2027-01-05T20:00:00Z",
        "expires_at": "2027-01-08T20:00:00Z",
        "remaining_seconds": 7200
      }
    }
  ]
}
```

<a name="api-10"></a>

### API-10 — Wyloguj się

- **Wejście.** Klient lub redaktor przesyła bieżące ciasteczko i token CSRF. Bez ciała i bez parametru wyboru konta lub sesji.
- **Sukces.** Moduł Konto unieważnia wyłącznie bieżącą sesję w rejestrze. `204` bez ciała z poleceniem usunięcia ciasteczka. Ponowne użycie tego identyfikatora w chronionej operacji daje `401`. Daty wypożyczenia i pozostałe sesje logowania nie zmieniają się.
- **Błędy.** `401` brak ważnej sesji, `403` błąd CSRF, `503` brak możliwości potwierdzenia odwołania w rejestrze. Wpływ wylogowania na trwającą transmisję pozostaje do uzgodnienia zgodnie z [§5.1](05_bezpieczenstwo_eksploatacja.md#sesja-logowania).

<a name="api-11"></a>

### API-11 — Przyjmij wynik od operatora

**Propozycja [ADR-004](adr/ADR-004-platnosci.md).** `POST /api/v1/payment-events` przyjmuje wyłącznie powiadomienia uwierzytelnionego operatora. API sprawdza pochodzenie i integralność komunikatu zgodnie z kontraktem do uzgodnienia. Sesja klienta nie uprawnia do przekazania wyniku.

Po normalizacji wymagane są `payment_id`, `provider_transaction_id`, `amount`, `currency` i `payment_status` (`CONFIRMED` albo `REJECTED`). API ustala zamówienie na podstawie zapisanej próby. Kwotę dziesiętną i walutę porównuje z próbą oraz należnością zamówienia. Referencję operatora można przypisać tylko raz, wyłącznie do zgodnej próby.

| Warunek | Odpowiedź API-11 | Skutek |
|---|---|---|
| Błąd uwierzytelnienia lub brak uprawnień | `401` lub `403` | Odrzucenie przed odczytem zamówienia. |
| Brak pola, niepoprawny format lub stan spoza kontraktu | `400` | Bez zapisu. `UNKNOWN` to stan ustalany przez Fanta. |
| Nieznany `payment_id` | `404` | Bez tworzenia próby lub prawa na podstawie komunikatu. |
| Inna kwota, waluta, sprzeczna lub zajęta referencja, wynik sprzeczny z zapisanym | `409` | Bez zmiany rozliczenia i prawa. Rozbieżność trafia do wyjaśnienia. |
| Zgodne identyfikatory, kwota, waluta i ten sam zapisany wynik końcowy | `204` | Także po utracie odpowiedzi lub wcześniejszej kontroli. Zachowujemy wszystkie daty i pierwotny wynik. |
| Pierwsze zgodne `CONFIRMED` dla otwartej próby | `204` po zatwierdzeniu | `PAID` i jedno `Rental` z `granted_at`. Pola `activated_at` i `expires_at` są puste. |
| Pierwsze zgodne `REJECTED` dla otwartej próby | `204` po zatwierdzeniu | `UNPAID`, brak prawa. |
| Przejściowy błąd zapisu | `503` | Wycofanie całej transakcji. Powtórzenie podlega tym samym kontrolom. |

**Wspólna obsługa wyniku.** Zgodnie z [ADR-002](adr/ADR-002-model-danych.md) API blokuje najpierw zamówienie, potem próbę. Ponownie odczytuje stan i sprawdza zgodność danych przed rozpoznaniem duplikatu. Próba otwarta ma stan `PENDING` lub `UNKNOWN` przy zamówieniu `PAYMENT_UNCONFIRMED`. Zmiany próby, zamówienia i ewentualnego wypożyczenia należą do jednej transakcji. [RI-02](#ri-02) i unikalny `Rental.order_id` zabezpieczają zapis. Konflikt unikalności wymaga wycofania zapisu i ponownej oceny danych. Odpowiedź `204` ma puste ciało. Błędy zawierają `code` i `message`, np. `{"code":"PAYMENT_CONFLICT","message":"Kwota różni się od należności."}`.

**Kontrola stanu po przerwie.** API wyszukuje transakcję u operatora według `provider_transaction_id`, a gdy go brakuje, według `payment_id`. Zapytanie odbywa się poza transakcją bazy. Oba sposoby wyszukiwania wymagają potwierdzenia w ramach [ZAL-02](01_karta_projektu.md#zal-02). Wiarygodny wynik końcowy przechodzi tę samą kontrolę i zapis co powiadomienie. Odczyt stanu nie wywołuje API-11. Brak odpowiedzi, brak referencji do wyszukania lub wynik nieostateczny pozostawia próbę bez rozstrzygnięcia. Po przekroczeniu czasu oczekiwania API zmienia tylko nadal oczekującą próbę na `UNKNOWN`. Jeśli w międzyczasie powiadomienie rozstrzygnęło próbę, API zachowuje wynik i kończy kontrolę. Dopóki wynik pozostaje nieznany, [RB-02](02_wymagania.md#rb-02) wyklucza przyznanie prawa i ponowne obciążenie. [Próby kontrolne w matrycy](06_macierz_sledzenia.md#kontrola-platnosci).

Przykład znormalizowanego powiadomienia po braku odpowiedzi w API-04. Po pierwszym zgodnym zapisie i po jego dokładnym powtórzeniu operator otrzyma `204`.

```json
{
  "payment_id": "50000000-0000-4000-8000-000000000005",
  "provider_transaction_id": "operator-105",
  "amount": "12.00",
  "currency": "PLN",
  "payment_status": "CONFIRMED"
}
```

<a name="api-12"></a>

### API-12 — Odnów zgodę w trwającym seansie

- **Wejście.** Klient podaje w ścieżce własny `playback_session_id` i w ciele polecenie `action` o wartości `RENEW`. API sprawdza właściciela, termin i stan seansu. Odnowienie dotyczy zgody u [dostawcy](#dostawca-odtwarzania), bez zmiany okresu wypożyczenia.
- **Sukces.** Tylko przy `teraz < expires_at` i `status = ACTIVE`. `200` zwraca identyfikator seansu, stan i pierwotny termin. Powtórzenie wymaga kolejnej kontroli. Nie powstaje nowy seans ani dodatkowe zajęte miejsce.
- **Błędy.** `400` błędny identyfikator lub polecenie, `401` brak sesji logowania, `403` niewłaściwa rola lub `RENTAL_EXPIRED`, `404` brak własnego seansu. Przy ważnym prawie `409` oznacza zakończony lub przerwany seans. `503` awaria rejestru albo brak potwierdzenia dostawcy. Bez pozytywnej kontroli nie wydajemy nowej zgody.

Żądanie i odpowiedź sekundę przed wygaśnięciem

```json
{"action": "RENEW"}
```

```json
{
  "playback_session_id": "70000000-0000-4000-8000-000000000007",
  "status": "ACTIVE",
  "expires_at": "2027-01-08T20:00:00Z"
}
```

Dokładnie o 20:00 UTC w tym dniu API-05 i API-12 zwracają `403`, nawet gdy zapis `EXPIRED` jest opóźniony.

```json
{"code": "RENTAL_EXPIRED", "message": "Upłynął termin dostępu do filmu."}
```

<a name="dostawca-odtwarzania"></a>

### Zewnętrzny kontrakt z dostawcą odtwarzania

Propozycja dla [C4-02](03_architektura.md#c4-02) i [SEQ-02](#seq-02). To wywołania wychodzące z API. Dostawca przekazuje film bezpośrednio do Web. Sposób uwierzytelnienia stron, mapowanie `film_id` na zasób dostawcy i format przekazania zgody do odtwarzacza wymagają uzgodnienia.

| Krok | Dane przekazane dostawcy | Oczekiwany wynik i reakcja na błąd |
|---|---|---|
| Sprawdzenie gotowości w API-05 | Referencja filmu | Gotowość, odmowa lub brak odpowiedzi. Samo sprawdzenie nie przyznaje dostępu. Przy braku gotowości API nie otwiera seansu. |
| Zgoda po zapisie w API-05, odnowienie w API-12 | Referencja filmu, `playback_session_id`, nieprzekraczalny `expires_at` | Dostawca wiąże transmisję z tym seansem i zatrzymuje ją najpóźniej w chwili wygaśnięcia. Brak potwierdzenia wymaga uzgodnienia stanu tego samego seansu. Zapisane daty pozostają w mocy. |
| Zatrzymanie w API-08 | `playback_session_id` | Potwierdzenie zatrzymania albo informacja, że transmisja już ustała. Po braku odpowiedzi sprawdzamy stan przed potwierdzeniem zakończenia. |

### Do uzgodnienia przed implementacją

- **Z operatorem płatności.** Format i weryfikacja powiadomień, identyfikatory transakcji, odpowiedzi i zasady ponawiania, sprawdzanie stanu przy braku odpowiedzi oraz ochrona przed ponownym obciążeniem. Ustalić obsługę opóźnionych i sprzecznych zdarzeń, uzgadniania rachunków i ewentualnych zwrotów.
- **W zespole i z zamawiającym.** Zatwierdzić sposób akceptacji zmienionej ceny i zachowania należności z chwili złożenia zamówienia, waluty, czas oczekiwania na operatora oraz warunki zezwolenia na kolejną próbę. Klucze ponowień, nazwy stanów technicznych i kody błędów są propozycjami.
- **Z dostawcą odtwarzania.** Sprawdzić możliwość wyegzekwowania terminu wygaśnięcia i dalsze zasady opisane w [PROC-02](02_wymagania.md#proc-02) oraz [C4-02](03_architektura.md#c4-02). Uzgodnić limit, sposób liczenia seansów, odzyskanie transmisji po awarii i zwalnianie miejsca po zerwaniu połączenia.
- **W zespole.** Ustalić reguły wyszukiwania, normalizację loginu, wymianę wyzwania i tokenu CSRF, wykrywanie duplikatów ofert, źródło wersji ceny oraz zaokrąglanie czasu w historii.

[Powiązania API-01–12 w matrycy śledzenia](06_macierz_sledzenia.md#powiazania-dane-api).
