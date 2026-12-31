# 4. Szczegółowy Projekt Danych i Logiki

**Status — szkic E15 do recenzji.** Model logiczny i kontrakty rozwijają [PROC-01](02_wymagania.md#proc-01) oraz [C4-02](03_architektura.md#c4-02). Typy i ograniczenia bazodanowe są propozycją dla relacyjnej bazy danych. W [ADR-001](adr/ADR-001-styl-architektury.md) styl architektury pozostaje propozycją.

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
        string login UK
        string role
        string status
    }
    Film {
        uuid film_id PK
        string title
        int release_year
        string genre
    }
    Offer {
        uuid offer_id PK
        uuid film_id FK
        string description
        decimal price
        string currency
        string status
    }
    RentalOrder {
        uuid order_id PK
        uuid account_id FK
        uuid offer_id FK
        decimal amount
        string currency
        string order_status
        string request_key
        timestamptz created_at
    }
    Payment {
        uuid payment_id PK
        uuid order_id FK
        string request_key
        string provider_transaction_id UK
        decimal amount
        string currency
        string payment_status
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
        timestamptz started_at
        timestamptz ended_at
        string status
    }
    AuditEvent {
        uuid event_id PK
        uuid account_id FK
        string event_type
        string resource_id
        timestamptz occurred_at
    }
```

Jedno zamówienie wskazuje jedną ofertę pojedynczego filmu. Zamówienie może istnieć bez próby płatności albo mieć kilka prób. Po potwierdzeniu zapłaty może uzyskać najwyżej jedno wypożyczenie. Zdarzenie audytowe związane z działaniem systemu lub operatora może nie mieć powiązanego konta. Sesja odtwarzania dotyczy seansu. Sesje logowania i fizyczny schemat bazy wymagają odrębnego dopracowania.

### Słownik danych

<a name="rental-order"></a>

#### RentalOrder — zamówienie wypożyczenia

| Atrybut | Typ | Wymagany | Ograniczenia i znaczenie |
|---|---|---|---|
| `order_id` | UUID | Tak | PK, identyfikator nadawany przez API. |
| `account_id` | UUID | Tak | FK → `Account.account_id`. Konto właściciela wynika z sesji klienta. |
| `offer_id` | UUID | Tak | FK → `Offer.offer_id`. Oferta musi być zdatna do zamówienia w chwili zapisu. |
| `amount`, `currency` | DECIMAL(12,2), CHAR(3) | Tak | Dodatnia kwota i waluta należności. Zapis warunków z chwili zamówienia to propozycja [RB-01](02_wymagania.md#rb-01). Dopuszczalne waluty do uzgodnienia. |
| `order_status` | ENUM | Tak | `UNPAID`, `PAYMENT_UNCONFIRMED`, `PAID`. Polskie odpowiedniki podano poniżej. |
| `request_key` | VARCHAR(128) | Tak | Proponowany klucz ponowienia API-03. Para `(account_id, request_key)` jest unikalna. |
| `created_at` | TIMESTAMPTZ | Tak | Czas zapisania zamówienia, podawany w UTC. |

<a name="payment"></a>

#### Payment — próba płatności

| Atrybut | Typ | Wymagany | Ograniczenia i znaczenie |
|---|---|---|---|
| `payment_id` | UUID | Tak | PK. Identyfikator próby przekazywany operatorowi jako referencja wypożyczalni. |
| `order_id` | UUID | Tak | FK → `RentalOrder.order_id`. Ponowienie płatności dotyczy tego samego zamówienia. |
| `request_key` | VARCHAR(128) | Tak | Proponowany klucz ponowienia API-04. Para `(order_id, request_key)` jest unikalna. |
| `provider_transaction_id` | VARCHAR(128) | Po ustaleniu | Referencja operatora. W wariancie z jednym operatorem wartość jest unikalna, gdy istnieje. |
| `amount`, `currency` | DECIMAL(12,2), CHAR(3) | Tak | Kwota i waluta zlecenia. Potwierdzenie musi odpowiadać próbie i należności zamówienia. |
| `payment_status` | ENUM | Tak | `PENDING`, `REJECTED`, `UNKNOWN`, `CONFIRMED`. Szczegóły instrumentu płatniczego pozostają u operatora. |
| `created_at` | TIMESTAMPTZ | Tak | Czas zarejestrowania próby przez API. |
| `confirmed_at` | TIMESTAMPTZ | Dla `CONFIRMED` | Czas przyjęcia wiarygodnego potwierdzenia przez API. Służy do pomiaru [CEL-01](01_karta_projektu.md#cel-01). |

| Wynik próby | Stan zamówienia bez wcześniej potwierdzonej zapłaty | Wypożyczenie |
|---|---|---|
| Brak próby | `UNPAID` · nieopłacone | Brak |
| `PENDING` · oczekiwanie na wynik lub `UNKNOWN` · brak rozstrzygnięcia | `PAYMENT_UNCONFIRMED` · bez potwierdzenia zapłaty | Brak |
| `REJECTED` · odrzucona | `UNPAID` · nieopłacone | Brak |
| `CONFIRMED` · potwierdzona | `PAID` · opłacone | Powstaje najwyżej jedno prawo. `activated_at` i `expires_at` mają początkowo wartość `null`. |

**Proponowana integralność zapisu.** Po sprawdzeniu zdarzenia operatora moduł Płatność zapisuje wynik, stan zamówienia i ewentualne przyznanie prawa w jednej lokalnej transakcji. Unikalny `Rental.order_id` chroni przed drugim prawem. Powtórzenie przyjętego potwierdzenia nie zmienia zapisanych czasów. Sprzeczne zdarzenia, w tym potwierdzenie drugiej transakcji dla opłaconego zamówienia, wymagają uzgodnienia z operatorem i nie zmieniają istniejącego prawa. Zewnętrzne wywołania odbywają się poza transakcją bazy. [RB-02](02_wymagania.md#rb-02) · [ADR-001](adr/ADR-001-styl-architektury.md).

**Granica czasu.** `granted_at` wskazuje chwilę przyznania prawa po zapłacie. Dopiero pierwsza udana zgoda na odtworzenie ustala `activated_at` i `expires_at = activated_at + 72 h`. Wznowienie zachowuje termin. [RB-03](02_wymagania.md#rb-03) · [RB-04](02_wymagania.md#rb-04).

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
        A->>A: Sprawdza właściciela i możliwość rozpoczęcia próby
        alt Odmowa lub nierozstrzygnięta wcześniejsza próba
            A-->>W: 403, 404 lub 409 — bez nowego zlecenia
        else Dozwolona nowa próba
            A->>D: Zapisuje próbę i stan bez potwierdzenia
            A->>P: Inicjuje transakcję dla payment_id
            alt Operator przyjął zlecenie
                P-->>A: Referencja operatora i dane do kontynuacji
                A->>D: Uzupełnia referencję bez zmiany rozstrzygniętego wyniku
                A-->>W: 202 — oczekiwanie na potwierdzenie
            else Brak odpowiedzi na zlecenie
                A->>D: Oznacza jako UNKNOWN tylko próbę nadal oczekującą
                A-->>W: 202 — brak potwierdzenia i brak prawa
            end
        end
        opt Operator wysyła wynik dla zarejestrowanej próby
            P->>A: API-11 POST /api/v1/payment-events
            A->>A: Weryfikuje źródło, referencje oraz warunki
            alt Wiarygodne pierwsze potwierdzenie umożliwia rozliczenie
                A->>D: Utrwala zapłatę i przyznaje jedno prawo
                A-->>P: 204 — zdarzenie przetworzone
            else Wiarygodna odmowa w nierozliczonej próbie
                A->>D: Zapisuje odrzucenie bez przyznania prawa
                A-->>P: 204 — zdarzenie przetworzone
            else Powtórzenie przyjętego wyniku
                A-->>P: 204 — bez ponownego zapisu skutków
            else Błędne lub sprzeczne zdarzenie
                A-->>P: 400, 401, 403, 404 lub 409 — bez zmiany prawa
            end
        end
        W->>A: API-09 GET /api/v1/orders
        A->>D: Pobiera tylko zamówienia klienta z wynikami i prawami
        A-->>W: 200 — historia własnych zamówień
        W-->>K: Stan zapłaty i okres dostępu, jeśli został ustalony
    end
```

Sekwencja pokazuje pierwsze zlecenie i możliwy wynik asynchroniczny. Jeżeli po przyjęciu zlecenia nie nadejdzie wiarygodny wynik, stan pozostaje bez potwierdzenia. Po uzgodnionym czasie próbę można oznaczyć jako `UNKNOWN`. Gdy powiadomienie rozstrzygnie wynik wcześniej, odpowiedź API-04 uwzględnia już zapisany stan próby. Szczegóły przekierowania klienta do operatora zależą od jego kontraktu. Sam powrót z bramki nie zastępuje potwierdzenia. Moduł Odtwarzanie i dostawca transmisji pozostają poza samym przepływem płatności. [PROC-01](02_wymagania.md#proc-01) · [C4-02](03_architektura.md#c4-02).

## 4.3. Specyfikacja interfejsów komunikacyjnych (API)

**Proponowane konwencje.** HTTPS, JSON UTF-8 i znaczniki czasu ISO 8601 w UTC. Pola kwot w JSON mają postać łańcuchów dziesiętnych, np. `"12.00"`. Operacje klienta wymagają ważnej sesji i roli klienta. Własność API ustala na podstawie sesji. API-11 przyjmuje wyłącznie zweryfikowane wywołania operatora. Format błędu to `{"code":"ORDER_NOT_FOUND","message":"Nie znaleziono zamówienia."}`. Przy `404` ciało nie ujawnia danych zamówienia ani tego, czy należy ono do innego konta.

Po sprawdzeniu tożsamości i własności API rozpoznaje ponowienie przed ponowną oceną warunków złożenia zamówienia albo rozpoczęcia płatności. Ten sam klucz nie oznacza zgody klienta na nowe warunki.

| Kontrakt | Metoda i ścieżka | Rola | Wymaganie |
|---|---|---|---|
| [API-03](#api-03) | `POST /api/v1/orders` | Klient | [FR-03](02_wymagania.md#fr-03) |
| [API-04](#api-04) | `POST /api/v1/orders/{id}/payments` | Klient, własne zamówienie | [FR-04](02_wymagania.md#fr-04) |
| [API-09](#api-09) | `GET /api/v1/orders` | Klient, własna historia | [FR-09](02_wymagania.md#fr-09) |
| [API-11](#api-11) | `POST /api/v1/payment-events` | Operator płatności | [FR-04](02_wymagania.md#fr-04) |

<a name="api-03"></a>

### API-03 — Złóż zamówienie

- **Wejście.** `offer_id`, `amount` i `currency` zaakceptowane przez klienta oraz nagłówek `Idempotency-Key`. API porównuje warunki z opublikowaną ofertą. Dane klienta pochodzą z sesji.
- **Sukces.** `201 Created` zwraca `order_id`, `offer_id`, `amount`, `currency`, `order_status: UNPAID` i `created_at`. Powtórzenie tego samego żądania z tym samym kluczem zwraca istniejące zamówienie (`200 OK`), bez drugiego zapisu.
- **Błędy.** `400` brak lub zły format pól lub klucza. `401` brak ważnej sesji. `403` rola inna niż klient. `404` oferta niedostępna. `409` zmiana warunków lub użycie klucza z innymi danymi.

<a name="api-04"></a>

### API-04 — Zleć płatność za zamówienie

- **Wejście.** `{id}` identyfikuje `order_id`. Nagłówek `Idempotency-Key`. Żądanie nie ma ciała. Należność API pobiera z zamówienia.
- **Sukces.** `202 Accepted` zwraca `payment_id`, `order_id`, `payment_status` i `checkout_url` lub `null`, gdy nie otrzymano adresu. Odpowiedź oznacza zarejestrowanie próby. Powtórzenie z tym samym kluczem zwraca tę samą próbę z bieżącym stanem (`200 OK`) bez ponownego zlecenia.
- **Błędy.** `400` błędny identyfikator lub klucz. `401` brak ważnej sesji. `403` niewłaściwa rola. `404` zamówienie nie istnieje w zbiorze klienta. `409` zamówienie opłacone, wcześniejsza próba nadal nierozstrzygnięta lub nowa próba niedozwolona. Nowa dozwolona próba ma nowy klucz i ten sam `order_id`. Sprawdzenie stanu i rejestrację próby trzeba wykonać atomowo przed wywołaniem operatora.

<a name="api-09"></a>

### API-09 — Odczytaj własną historię

- **Wejście.** Bez ciała. Opcjonalny filtr `order_id` zawęża wynik w obrębie konta z sesji. Brak filtra oznacza listę własnych zamówień.
- **Sukces.** `200 OK` zwraca obiekt `items`. Każdy element zawiera `order_id`, `title`, `amount`, `currency`, `order_status`, `payment_status` (`null` przed pierwszą próbą) oraz `rental` (`null`, gdy nie przyznano prawa). Przy rozliczonym zamówieniu widoczny jest wynik potwierdzonej próby. Przy nierozliczonym — wynik ostatniej zarejestrowanej próby.
- **Dostęp.** `rental` zawiera `rental_id`, `granted_at`, `activated_at`, `expires_at` i wyliczone po stronie API `remaining_seconds`. Do pierwszej zgody pola `activated_at`, `expires_at` i `remaining_seconds` mają wartość `null`. Od chwili wygaśnięcia pozostały czas wynosi `0`.
- **Błędy.** `400` zły format filtra. `401` brak ważnej sesji. `403` niewłaściwa rola. `404` wskazanego zamówienia nie znaleziono w zbiorze konta. Lista bez zamówień zwraca `200` i puste `items`.

<a name="api-11"></a>

### API-11 — Przyjmij wynik od operatora

- **Wejście.** Wstępny kontrakt danych po normalizacji obejmuje `payment_id`, `provider_transaction_id`, `amount`, `currency` i `payment_status` (`CONFIRMED` albo `REJECTED`). Format komunikatu i uwierzytelnianie zależą od operatora.
- **Sukces.** `204 No Content` po trwałym zapisie lub rozpoznaniu dokładnego powtórzenia wyniku dla tej samej próby i transakcji. Pierwsze prawidłowe potwierdzenie rozlicza zamówienie i przyznaje jedno prawo. Ponowienie nie wydaje kolejnego prawa i nie rozpoczyna odliczania.
- **Błędy.** `400` niepoprawne pola lub wynik. `401` brak lub błąd uwierzytelnienia operatora. `403` zidentyfikowane źródło bez uprawnień. `404` nieznana próba. `409` niezgodność kwoty, waluty, referencji lub stanu. Przy przejściowym błędzie zapisu proponuje się `503`, bez potwierdzania przyjęcia zdarzenia.

### Do uzgodnienia przed implementacją

- **Z operatorem płatności.** Format i weryfikacja powiadomień, identyfikatory transakcji, odpowiedzi i zasady ponawiania, sprawdzanie stanu przy braku odpowiedzi oraz ochrona przed ponownym obciążeniem. Ustalić obsługę opóźnionych i sprzecznych zdarzeń, uzgadniania rachunków i ewentualnych zwrotów.
- **W zespole i z zamawiającym.** Zatwierdzić sposób akceptacji zmienionej ceny i zachowania należności z chwili złożenia zamówienia, waluty, czas oczekiwania na operatora oraz warunki zezwolenia na kolejną próbę. Klucze ponowień, nazwy stanów technicznych i kody błędów są propozycjami.
- **Z dostawcą odtwarzania.** Sprawdzić możliwość wyegzekwowania terminu wygaśnięcia i dalsze zasady opisane w [PROC-02](02_wymagania.md#proc-02) oraz [C4-02](03_architektura.md#c4-02). SEQ-01 nie rozstrzyga limitu seansów ani zwalniania miejsca.

[Powiązania E15 w matrycy śledzenia](06_macierz_sledzenia.md#powiazania-dane-api).
