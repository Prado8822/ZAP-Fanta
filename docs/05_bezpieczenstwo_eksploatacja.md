# 5. Bezpieczeństwo, Infrastruktura i Eksploatacja

<!--
Właściciel wiodący: Projektant Danych i Bezpieczeństwa. Termin: v0.9.
Minimum: model uwierzytelniania; macierz RBAC (role z 2.1 × operacje/zasoby z API); analiza danych osobowych (RODO);
parametry infrastruktury; RTO/RPO i polityka kopii zapasowych.
Typowe błędy: role inne niż aktorzy z rozdz. 2.1; "dane są bezpieczne" bez mechanizmu; brak podstawy prawnej i okresu
retencji dla danych osobowych; RTO/RPO niezgodne z NFR dostępności; backup bez testu odtworzenia.
-->

<a name="sesja-logowania"></a>

## 5.1. Model uwierzytelniania i autoryzacji

**Propozycja do uzgodnienia — [ADR-003](adr/ADR-003-logowanie.md).** Moduł Konto w API prowadzi konta lokalne i rejestr sesji logowania. Poniższe parametry są propozycją dla MVP. Obowiązują granice [uprawnień trzech aktorów](02_wymagania.md#uprawnienia).

### Rejestracja i ochrona kont

- **Gość** zakłada konto klienta ([FR-06](02_wymagania.md#fr-06)). API nadaje wyłącznie rolę `CUSTOMER`. Unikalność znormalizowanego loginu w [Account](04_dane_i_logika.md#account) zapobiega utworzeniu drugiego konta przy równoczesnej rejestracji. Zajęty login nie daje dostępu do istniejącego konta. Po rejestracji trzeba się zalogować.
- **Klient i redaktor** podają login i hasło ([FR-02](02_wymagania.md#fr-02)). Proponujemy co najmniej 15 znaków i odrzucanie haseł znanych z wycieków. Biblioteka zapisuje skrót Argon2id z osobną losową solą dla każdego hasła. API ogranicza tempo prób według konta i źródła. W razie błędu zwraca wspólny komunikat o nieudanym logowaniu.
- **Redaktor katalogu** otrzymuje rolę `EDITOR` poza publiczną rejestracją. Po sprawdzeniu hasła API żąda potwierdzenia jednorazowego wyzwania kluczem bezpieczeństwa WebAuthn przypisanym do konta. Wyzwanie wiążemy z próbą logowania i ograniczamy w czasie. Brak, błąd lub ponowne użycie potwierdzenia wyklucza utworzenie sesji. Po zgłoszeniu utraty klucza API unieważnia jego powiązanie z kontem. Publikacja pozostaje zablokowana do weryfikacji tożsamości i powiązania nowego klucza.

### Cykl sesji logowania

Poniższe reguły dotyczą żądań wysyłanych przez przeglądarkę użytkownika. [Powiadomienie operatora](04_dane_i_logika.md#api-11) ma odrębne uwierzytelnienie.

| Zdarzenie | Działanie API i skutek dla użytkownika |
|---|---|
| Udane logowanie | Bezpośrednio przed wydaniem nowego losowego identyfikatora API sprawdza aktualną rolę, stan `ACTIVE` i komplet wymaganych składników. W rejestrze zapisuje skrót identyfikatora, powiązanie z kontem, czasy utworzenia i ostatniej aktywności, potwierdzone składniki i stan odwołania. |
| Żądanie chronione | API sprawdza sesję, aktualny stan i rolę konta oraz własność zasobu. Dla nieważnej sesji zwraca `401`, dla roli bez uprawnień `403`. Przy każdej próbie publikacji sprawdza w sesji potwierdzenie obu składników, także przy bezpośrednim wywołaniu API. Bez dostępu do rejestru odmawia wykonania operacji. |
| Upływ czasu | Proponujemy wygaśnięcie po 30 minutach bezczynności lub po 8 godzinach od logowania, zależnie od tego, co nastąpi wcześniej. Od osiągnięcia granicy API wymaga ponownego logowania. Po udanej operacji użytkownika API aktualizuje czas ostatniej aktywności. Nie przesuwa to granicy 8 godzin. |
| Wylogowanie | Na żądanie użytkownika API unieważnia bieżącą sesję w rejestrze i poleca przeglądarce usunąć ciasteczko. Po potwierdzeniu wylogowania ten sam identyfikator nie działa nawet w innej karcie. Pozostałe sesje konta zachowują własne terminy. |
| Odwołanie wszystkich sesji | Blokada konta, zmiana roli, reset hasła lub zgłoszenie utraty klucza unieważniają wszystkie sesje konta i oczekujące wyzwania. Odblokowanie nie przywraca sesji. Konto `BLOCKED` nie może się zalogować. |

Web i API proponujemy udostępnić pod wspólnym adresem HTTPS. Przeglądarka przesyła identyfikator tylko w ciasteczku z atrybutami `Secure`, `HttpOnly` i `SameSite=Lax`, bez atrybutu `Domain`. Dla operacji zmieniających stan, w tym wylogowania, API sprawdza token CSRF. Do dzienników nie trafiają hasła, odpowiedzi na wyzwania ani identyfikatory sesji.

### Sesja logowania a seans odtwarzania

Sesja logowania identyfikuje użytkownika wobec API. [PlaybackSession](04_dane_i_logika.md#playback-session) opisuje pojedynczy seans w ramach wypożyczenia. Zakończenie seansu nie wylogowuje klienta. Po utracie sesji logowania klient musi ponownie się uwierzytelnić, zanim poprosi o nową zgodę lub jej odnowienie.

Potwierdzenie płatności daje prawo do filmu. **72 godziny biegną od pierwszej udanej zgody na odtworzenie** ([ST-01](04_dane_i_logika.md#st-01)). Odmowa przed pierwszą zgodą pozostawia obie daty puste. Wylogowanie, odwołanie sesji, ponowne logowanie i wznowienie nie zmieniają terminu. Sposób przerwania już trwającej transmisji po wylogowaniu lub blokadzie i zwolnienie miejsca po utracie łączności wymagają uzgodnienia z dostawcą. Najpóźniej w chwili wygaśnięcia wypożyczenia dostęp ustaje ([SEQ-02](04_dane_i_logika.md#seq-02)).

<a name="kontrola-logowania"></a>

### Próby przed przyjęciem propozycji

1. **Dwa urządzenia.** Zalogować klienta na obu. Po wylogowaniu na pierwszym ponowić odczyt własnej historii ze starym identyfikatorem. Oczekujemy `401` na pierwszym i dostępu na drugim. Po blokadzie oba identyfikatory muszą być nieważne również po odblokowaniu.
2. **Dwa zegary.** Sprawdzić żądania tuż przed i dokładnie na każdej granicy sesji w oddzielnych próbach. Po ponownym logowaniu porównać w [API-09](04_dane_i_logika.md#api-09) daty aktywacji i wygaśnięcia z poprzednimi. Dla prawa bez pierwszej zgody oba pola pozostają puste.
3. **Redakcja.** Każdą z [20 prób NFR-06](02_wymagania.md#pomiar-06) zaczynamy bez sesji i z poprawnym hasłem. W każdej oczekujemy wyzwania. Formularz ma być dostępny po 10 poprawnych potwierdzeniach i niedostępny po 5 błędnych oraz 5 pominiętych. Osobno sprawdzić odmowę publikacji przez API bez drugiego składnika i po odebraniu roli ([SEQ-03](04_dane_i_logika.md#seq-03)). To plan weryfikacji.

**Do uzgodnienia** pozostają format loginu, progi ograniczania prób, czasy sesji i wyzwania, nadawanie roli oraz procedura wydawania i wymiany klucza.

Zalecenia techniczne OWASP — [logowanie](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html), [ochrona haseł](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [drugi składnik](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html), [sesje](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) i [ochrona przed CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).

<a name="rbac"></a>

### Macierz uprawnień do operacji API (RBAC)

Kolumny odpowiadają rolom z [§2.1](02_wymagania.md#uprawnienia). **✔** oznacza dostęp po spełnieniu warunków, **✖** brak uprawnienia, a **własne** dodatkową kontrolę właściciela konkretnego zasobu. Obowiązuje rola w chwili żądania. W API-02 oceniamy rozpoczęcie logowania. Użytkownik przystępuje do niego jako gość. Po uwierzytelnieniu uzyskuje dostęp do własnego konta klienta lub redaktora. Obsługa ponownego logowania przy aktywnej sesji pozostaje do uzgodnienia.

Warunki wynikają z [kontraktów §4.3](04_dane_i_logika.md#kontrakty-api). Kody odpowiedzi i mechanizmy z [ADR-003](adr/ADR-003-logowanie.md) i [ADR-004](adr/ADR-004-platnosci.md) są propozycjami. Przykłady odmów zakładają poprawność pozostałych danych żądania.

| Operacja | [Gość](02_wymagania.md#act-01) ACT-01 | [Klient](02_wymagania.md#act-02) ACT-02 | [Redaktor katalogu](02_wymagania.md#act-03) ACT-03 | Warunek dostępu | Przykład odmowy i skutek |
|---|:---:|:---:|:---:|---|---|
| [API-01](04_dane_i_logika.md#api-01) Wyszukanie filmu | ✔ | ✔ | ✔ | Publicznie dostępne są tylko oferty `PUBLISHED`. | Pusty `title` daje `400`. Dla tytułu z samą ofertą wycofaną zwracamy `200` i pustą listę, bez ceny. |
| [API-02](04_dane_i_logika.md#api-02) Logowanie | ✔ | ✖ | ✖ | Konto `ACTIVE` i poprawne hasło. Redaktor po `202` musi potwierdzić wyzwanie. | Ponowne użycie odpowiedzi na wyzwanie daje `401`. Sesja nie powstaje. |
| [API-03](04_dane_i_logika.md#api-03) Zamówienie | ✖ | ✔ | ✖ | API przypisuje zamówienie do konta z sesji i sprawdza ofertę oraz cenę. | Gość potwierdza zamówienie. Otrzymuje `401`, zamówienie nie powstaje. |
| [API-04](04_dane_i_logika.md#api-04) Zlecenie płatności | ✖ | własne | ✖ | Sprawdzić właściciela przed rozpoznaniem ponowienia i oceną stanu zamówienia. | Cudzy `order_id` daje `404`. API nie rejestruje próby ani nie wysyła zlecenia. |
| [API-05](04_dane_i_logika.md#api-05) Rozpoczęcie seansu | ✖ | własne | ✖ | Własne prawo po potwierdzeniu płatności. Sprawdzić termin także przy ponowieniu. Nowy seans wymaga gotowości dostawcy i wolnego miejsca. | Cudzy `rental_id` daje `404`. API nie otwiera seansu, nie zajmuje miejsca i nie uruchamia zegara. |
| [API-06](04_dane_i_logika.md#api-06) Rejestracja | ✔ | ✖ | ✖ | Gość może założyć wyłącznie konto `CUSTOMER` z wolnym loginem. | Próba nadania sobie roli `EDITOR` daje `403`. Konto nie powstaje. |
| [API-07](04_dane_i_logika.md#api-07) Publikacja oferty | ✖ | ✖ | ✔ | Przy każdym zapisie sprawdzić bieżącą rolę `EDITOR` i oba składniki logowania. | Klient przesyła poprawną ofertę. Otrzymuje `403`, bez zapisu filmu, oferty i zdarzenia publikacji. |
| [API-08](04_dane_i_logika.md#api-08) Zakończenie seansu | ✖ | własne | ✖ | Sprawdzić właściciela przed zatrzymaniem i przy ponowieniu. Dla własnego seansu w stanie `INTERRUPTED` proponujemy `409`. | Próba zatrzymania cudzego aktywnego seansu daje `404`. Transmisja trwa, miejsce pozostaje zajęte. |
| [API-09](04_dane_i_logika.md#api-09) Historia i szczegóły | ✖ | własne | ✖ | Ograniczyć zbiór do konta z sesji, dopiero potem zastosować filtr `order_id`. | Cudze zamówienie daje `404` bez danych. Redaktor otrzymuje `403` nawet wtedy, gdy zna identyfikator. |
| [API-10](04_dane_i_logika.md#api-10) Wylogowanie | ✖ | własne | własne | Unieważnić wyłącznie bieżącą sesję rozpoznaną po ciasteczku. | Błędny token CSRF daje `403`. Sesje pozostają ważne na dotychczasowych zasadach. |
| [API-11](04_dane_i_logika.md#api-11) Wynik płatności | ✖ | ✖ | ✖ | Wymagany [dostęp techniczny operatora](#operator-api-11). | Klient przesyła `CONFIRMED` tylko z własnym ciasteczkiem. Otrzymuje `401`, bez zmiany rozliczenia i prawa. |
| [API-12](04_dane_i_logika.md#api-12) Kontynuacja seansu | ✖ | własne | ✖ | Własny seans `ACTIVE` i czas UTC wcześniejszy niż `expires_at`. | Cudzy seans daje `404`. API nie wysyła dostawcy zgody na kontynuację. |

<a name="kontrola-wlasciciela"></a>

### Kontrola właściciela przy każdym żądaniu

1. **Ustalenie konta.** W operacjach chronionych API sprawdza [sesję logowania](#sesja-logowania) i aktualną rolę. Brak ważnej sesji daje `401`, a brak uprawnienia danej roli `403`. Dla zmian z Web obowiązuje też kontrola CSRF. Awaria rejestru sesji przerywa operację z `503`.
2. **Ograniczenie danych.** API porównuje konto z sesji z [RentalOrder.account_id](04_dane_i_logika.md#rental-order). Dla wypożyczenia przechodzi przez `Rental.order_id`, dla seansu najpierw przez `PlaybackSession.rental_id`. Cudzy i nieistniejący zasób klienta dają identyczne `404` z tym samym komunikatem dla danej operacji. Kontrola poprzedza ujawnienie stanu, zwrócenie wyniku ponowienia i kontakt z dostawcą.
3. **Ocena stanu.** Po sprawdzeniu właściciela można zgłosić konflikt `409`, np. brak miejsca przy nowym seansie. W API-05 i API-12 wygaśnięcie własnego prawa daje `403` (`RENTAL_EXPIRED`) od chwili `expires_at`. Odmowa przed pierwszą zgodą nie uruchamia 72 godzin. Wznowienie i zakończenie seansu zachowują pierwotny termin.

**Przykład API-08.** Klient B podaje identyfikator aktywnego seansu klienta A. API odrzuca żądanie przed kontaktem z dostawcą. Pola `status` i `ended_at` pozostają bez zmian. Gdy A zakończy seans, powtórzenie przez A daje `204`, a przez B nadal `404`. Tak samo chronimy seans `EXPIRED`. Automatyczne wygaśnięcie w [SEQ-02](04_dane_i_logika.md#seq-02) działa niezależnie od żądania klienta.

<a name="operator-api-11"></a>

### Dostęp techniczny operatora płatności

[Operator płatności](01_karta_projektu.md#int-05) może przekazać wynik własnej transakcji przez `POST /api/v1/payment-events`. Uprawnienie dotyczy tylko tej operacji. API sprawdza tożsamość nadawcy, integralność komunikatu i uprawnienie do zgłoszenia wyniku przed odczytem zamówienia. Brak poprawnego uwierzytelnienia daje `401`, a potwierdzona tożsamość bez wymaganego uprawnienia `403`. Sposób weryfikacji wymaga uzgodnienia z operatorem zgodnie z [ADR-004](adr/ADR-004-platnosci.md).

Dla uprawnionego nadawcy [API-11](04_dane_i_logika.md#api-11) wiąże `payment_id` z zapisaną próbą i sprawdza referencję operatora, kwotę, walutę oraz wynik. Nieznana próba daje `404`, rozbieżność `409` bez zmiany rozliczenia. Zgodne `CONFIRMED` przyznaje jedno prawo bez aktywacji. `REJECTED` i brak potwierdzenia nie dają prawa. Po zatwierdzeniu wyniku lub rozpoznaniu dokładnej kopii API zwraca `204`. Powtórzenie zachowuje daty wypożyczenia.

[Plan kontroli odmów](06_macierz_sledzenia.md#kontrola-rbac) obejmuje pomiar NFR-05 oraz dodatkowe próby dla płatności, wypożyczeń i seansów.

<a name="rodo"></a>

## 5.2. Ochrona danych osobowych i zgodność z regulacjami (RODO)

**Projekt do uzgodnienia z administratorem danych.** W [słowniku ERD-01](04_dane_i_logika.md#slownik-danych) oznaczono 1 pole B (login) i 36 pól P (powiązanych z osobą). [Film](04_dane_i_logika.md#film) i [Offer](04_dane_i_logika.md#offer) opisują katalog. Po powiązaniu z zamówieniem tytuł ujawnia wybór klienta, a po powiązaniu ze zdarzeniem publikacji można ustalić autora. Pseudonim nadal pozwala na powiązanie z osobą, jeżeli zachowano klucz.

### Jak czytać tabelę

Litery odnoszą się do art. 6 ust. 1 [RODO](https://eur-lex.europa.eu/eli/reg/2016/679/oj/pol/pdf). **Każda podstawa i każdy okres retencji w tabeli wymagają weryfikacji.** Dla **b** sprawdzamy, czy dane są niezbędne do wykonania umowy z daną osobą lub do działań na jej żądanie przed zawarciem umowy. Dla **c** trzeba wskazać konkretny obowiązek wynikający z prawa UE lub krajowego i zakres wymaganych dokumentów. Dla **f** trzeba udokumentować interes, niezbędność i wynik ważenia interesów z prawami osoby. Uprawnienie do odtworzenia filmu nie jest zgodą na przetwarzanie danych.

W każdym wierszu rozpatrujemy wnioski o **dostęp i kopię, sprostowanie, usunięcie oraz ograniczenie przetwarzania** (art. 15–18). Kolumna praw wskazuje dodatkowo, kiedy zbadać **przenoszenie** (art. 20) lub **sprzeciw** (art. 21). Przy wielu celach oceniamy każdy osobno. Dostęp techniczny wymaga odrębnego upoważnienia i rejestracji operacji. Nie rozszerza [ról w API](#rbac).

<a name="zakres-danych"></a>

### Dane, odbiorcy i terminy

| Kategoria i pola | Cel i podstawa do sprawdzenia | Dostęp i zabezpieczenia | Proponowany termin i usuwanie | Dodatkowe prawa do oceny |
|---|---|---|---|---|
| [Account](04_dane_i_logika.md#account) — `account_id`, `login`, `role`, `status` | Rozpoznanie klienta (b). Kontrola uprawnień redaktora (f, sprawdzić też warunki jego zatrudnienia). | Moduł Konto sprawdza rolę i stan. Użytkownik działa na własnym koncie. Login oddzielamy od identyfikatorów w historii. | Do zamknięcia konta klienta lub zakończenia pracy redaktora. Odwołać sesje, usunąć login i powiązania zgodnie z procedurą poniżej. | Przenoszenie danych klienta, sprzeciw redaktora przy f. |
| Poświadczenia poza ERD — skrót hasła z solą, identyfikator i klucz publiczny WebAuthn, wyzwanie | Uwierzytelnienie klienta (b), ochrona publikacji przed przejęciem konta (f). | Tylko moduł Konto. Argon2id, klucz prywatny pozostaje u redaktora. Bez zapisu haseł wprost. | Usunąć stare dane przy zmianie hasła, odpięciu klucza lub zamknięciu konta. Wyzwanie skasować po użyciu, odwołaniu lub upływie ustalonego limitu. | Sprzeciw przy f. Przenoszenie przy b ocenić dla danych dostarczonych, oddzielnie od skrótów. |
| [Sesja logowania](#sesja-logowania) — skrót identyfikatora, konto, czasy, składniki i odwołanie | Utrzymanie dostępu klienta (b), kontrola dostępu redaktora (f). | Rejestr modułu Konto. W przeglądarce tylko własne ciasteczko Secure, HttpOnly i SameSite. | Do wylogowania, odwołania, 30 min bezczynności lub 8 h od logowania, zależnie od pierwszego zdarzenia. Unieważnić i usunąć wpis, odrzucać nieznany identyfikator. | Sprzeciw przy f. Oceniać przenoszenie danych dostarczonych przy b oddzielnie od stanu sesji. |
| [RentalOrder](04_dane_i_logika.md#rental-order) — `order_id`, `account_id`, `offer_id`, `amount`, `currency`, `order_status`, `request_key`, `created_at` | Zapis zamówienia i własna historia (b). | API przypisuje właściciela z sesji. Klient widzi własne podsumowanie, bez klucza ponowienia. | Do zamknięcia konta dla uzgodnionego zakresu historii. Po rozliczeniu i zakończeniu praw usunąć zależności i zamówienie. Uzgodnić wcześniejszy limit dla porzuconych zamówień. | Przenoszenie m.in. danych o wyborze oferty. |
| [Payment](04_dane_i_logika.md#payment) — `payment_id`, `order_id`, `request_key`, `provider_transaction_id`, `amount`, `currency`, `payment_status`, `created_at`, `confirmed_at` | Rozliczenie i rozpoznanie ponowienia (b). Osobno dokumenty wymagane prawem (c, jeśli dotyczy). | Moduł płatności. Klient widzi wynik własnej próby. Bez danych karty. Ograniczyć odczyt referencji. | Pełne dane do uzgodnienia wyniku i końca okna ponowień. Usunąć zbędne szczegóły, wynik zachować na czas historii. Wydzielone dokumenty usunąć po terminie z właściwego przepisu. | Przenoszenie przy b w zakresie danych dostarczonych przez osobę. |
| [Rental](04_dane_i_logika.md#rental) — `rental_id`, `order_id`, `granted_at`, `activated_at`, `expires_at` | Przyznanie prawa, kontrola terminu i historia (b). | API sprawdza właściciela przez zamówienie. Klient widzi własne daty w [API-09](04_dane_i_logika.md#api-09). | Zachować na czas prawa i uzgodnionej historii. Po ustaniu obu celów usunąć po seansach. Uzgodnić los prawa bez pierwszej aktywacji. | Przy przenoszeniu odróżnić aktywność klienta od wyliczonego terminu. |
| [PlaybackSession](04_dane_i_logika.md#playback-session) — `playback_session_id`, `rental_id`, `request_key`, `started_at`, `ended_at`, `status` | Obsługa seansu, limitu i powtórzeń (b). | API sprawdza [właściciela](#kontrola-wlasciciela) również przy zatrzymaniu i ponowieniu. Bez loginu u dostawcy. | Do zakończenia i uzgodnienia stanu z dostawcą. Po upływie okna ponowień usunąć seans. Po przerwaniu uzgodnić z dostawcą czas oczekiwania na ustalenie stanu. | Przenoszenie danych o aktywności, jeśli spełnia warunki art. 20. |
| [AuditEvent](04_dane_i_logika.md#audit-event) — `event_id`, `account_id`, `event_type`, `resource_id`, `occurred_at` | Wyjaśnienie zmian i incydentów (f). Zasób może identyfikować osobę nawet bez autora. | Upoważniony zespół bezpieczeństwa. Bez nadpisywania wpisów. Opcjonalne [FR-14](02_wymagania.md#fr-14) pokazuje redaktorowi tylko własne publikacje. | Propozycja 90 dni od zdarzenia na wyjaśnienie zgłoszeń. Usuwać całe wpisy po terminie. Osobno ocenić potrzebę zachowania dowodu incydentu. | Sprzeciw. Korekta przez powiązany wpis. |
| Logi techniczne — czas, kod operacji i błędu, pseudonim źródła, także dla gościa | Wykrywanie nadużyć i diagnostyka (f). | Upoważniona obsługa bezpieczeństwa. Bez treści żądań, tytułów, pełnego IP, referencji płatności, haseł, ciasteczek i identyfikatorów sesji. | Propozycja 7 dni od wpisu na analizę awarii. Codziennie usuwać starsze wpisy i zbędne mapowania pseudonimów. | Sprzeciw. |
| [Operator płatności](#operator-api-11) — API-04 wysyła `payment_id`, `amount`, `currency`. Operator zwraca adres `checkout_url`, jeśli jest dostępny. Wynik w API-11 zawiera też `provider_transaction_id` i `payment_status`. | Zlecenie i uzgodnienie płatności (b dla przekazania przez Fanta). | Uwierzytelnione strony, kontrola integralności i kwoty. Bez tytułu i loginu. Nie logować adresu płatności. Dane karty pozostają u operatora. | Po weryfikacji usunąć komunikat, zachować wynik według reguły Payment. Adres usunąć po wygaśnięciu lub rozliczeniu. Uzgodnić okres i potwierdzenie usunięcia u operatora. | Przenoszenie w zakresie b. Ustalić adresata żądania dla danych operatora. |
| [Dostawca odtwarzania](04_dane_i_logika.md#dostawca-odtwarzania) — referencja filmu przy sprawdzeniu gotowości, dodatkowo `playback_session_id` i `expires_at` przy zgodzie i odnowieniu | Dostarczenie i zatrzymanie transmisji (b dla przekazania przez Fanta). | Dostawca otrzymuje przy zatrzymaniu tylko identyfikator seansu. Uwierzytelnić strony. Bez historii i płatności. | Po potwierdzeniu końca usunąć mapowanie transmisji. Uzgodnić termin dla braku odpowiedzi oraz usuwanie danych połączenia Web, w tym IP, u dostawcy. | Przenoszenie w zakresie b. Ustalić obsługę żądań dotyczących transmisji. |
| Kopie bazy i dziennik transakcji (WAL) — także kopie danych powyżej, jeśli zapisano je w bazie | Odtworzenie po awarii. Sprawdzić podstawy danych źródłowych (b, c, f) i niezbędność kopii dla każdego celu. | Tylko upoważniona obsługa odtworzeń. Szyfrowanie, klucz poza kopią, ewidencja odczytów, brak dostępu z Web. | Propozycja do 30 dni od utworzenia na odtworzenie po późno wykrytym błędzie. Usuwać wygasłe zestawy i WAL po zapewnieniu ciągłości odtwarzania. | Według danych źródłowych. Przy odtworzeniu ponownie zastosować wykonane żądania. |

<a name="prawa-osob"></a>

### Obsługa wniosków i usuwanie

1. **Przyjęcie.** W informacji dla osoby podać administratora, kontakt, cele, podstawy, odbiorców, okresy lub kryteria i prawa. Wyznaczyć bezpieczny kanał także po zamknięciu konta. Przy uzasadnionych wątpliwościach poprosić tylko o dane potrzebne do potwierdzenia tożsamości. Termin odpowiedzi według art. 12 ust. 3–4 wynosi co do zasady miesiąc od otrzymania wniosku. O przedłużeniu do dwóch dodatkowych miesięcy ze względu na złożoność lub liczbę żądań poinformować w pierwszym miesiącu z uzasadnieniem. Przy odmowie podać powód oraz możliwość skargi do Prezesa UODO i drogi sądowej.
2. **Zakres.** Wyszukać powiązania po koncie, zamówieniu, płatności, wypożyczeniu, seansie i zasobie w dzienniku. Zweryfikować zakres u odbiorców. Przygotować kopię z ochroną praw innych osób. Osobno proponujemy eksport JSON danych dostarczonych przez osobę, gdy przetwarzanie jest zautomatyzowane i oparte na umowie lub zgodzie. Nie udostępniać aktywnych poświadczeń. Historia w API-09 sama nie realizuje całego wniosku.
3. **Decyzja.** Sprostować błędne dane i oznaczyć ograniczenia przed kolejnym użyciem. Przy sprzeciwie wobec f ocenić szczególną sytuację osoby i przesłanki dalszego przetwarzania z art. 21. Wstrzymać przetwarzanie objęte sprzeciwem, chyba że przeważają ważne prawnie uzasadnione podstawy lub dane są potrzebne do ustalenia, dochodzenia lub obrony roszczeń. Przed usunięciem sprawdzić art. 17, w tym wyjątki dla obowiązku prawnego lub roszczeń. W razie wyjątku wydzielić tylko potrzebne dane z datą kolejnego przeglądu. Powiadomić odbiorców o sprostowaniu, usunięciu lub ograniczeniu zgodnie z art. 19, chyba że jest to niemożliwe lub wymaga niewspółmiernego wysiłku.
4. **Realizacja.** Po ustaniu celu usunąć dane albo nieodwracalnie je zanonimizować. Przy zamykaniu konta natychmiast odwołać dostęp. Nie usuwać kaskadowo zamówień z otwartą płatnością lub ważnym prawem. Sprawdzić odwołania w audycie, usunąć zależne seanse, wypożyczenia i próby płatności przed zamówieniem, a konto na końcu. Jeżeli klucze obce lub obowiązkowe pola blokują wcześniejsze usunięcie części danych, trzeba uzgodnić wydzielenie minimalnego archiwum i zmianę modelu przed wdrożeniem ([RI-06](04_dane_i_logika.md#ri-06)).
5. **Kopie.** Odizolować starsze kopie od bieżącego użycia. Przed udostępnieniem odtworzonej bazy zastosować ponownie korekty, ograniczenia i usunięcia z oddzielnego, chronionego wykazu. Dostęp do wykazu ograniczyć do obsługi wniosków i odtworzeń. Zachować tylko referencję, rodzaj i czas operacji do wycofania ostatniej objętej kopii. Dla wykazu zweryfikować podstawę c w związku z wykonaniem żądania oraz zakres praw osoby. Nie przywracać ważności dawnym sesjom logowania ([ADR-003](adr/ADR-003-logowanie.md)). Sprawdzić wynik i usunąć zbędne wpisy wykazu.

### Co wymaga decyzji przed wdrożeniem

- **Okresy i zabezpieczenia.** Uzasadnić osobno czas historii, okna ponowień, obsługę nierozstrzygniętych płatności, terminy przeglądów i wyjątki. Potwierdzić szyfrowanie transmisji (TLS) i danych w spoczynku, rozdzielenie kluczy, zakres upoważnień i kontrolę usuwania. **72 godziny od pierwszej udanej zgody na odtworzenie** wyznaczają koniec dostępu do filmu. Wznowienie nie przesuwa terminu. Okres przechowywania historii ustalamy osobno.
- **Dostawcy.** Dla każdej operacji ustalić, kto decyduje o celach i sposobach przetwarzania. Przy powierzeniu uzgodnić warunki z art. 28, w tym pomoc przy wnioskach oraz zwrot lub usunięcie danych. Przy wspólnym ustalaniu celów i sposobów określić odpowiedzialność zgodnie z art. 26. Dla samodzielnych administratorów sprawdzić własne cele, podstawy i okresy. Potwierdzić lokalizacje, dalszych odbiorców i ewentualne przekazania poza EOG (rozdział V).
- **Dane szczególnych kategorii i dzieci.** ERD-01 nie przewiduje pól z art. 9 ani daty urodzenia. Ocenić ryzyko wnioskowania z historii filmów i wykluczyć takie profilowanie z projektu. Uzgodnić, czy dzieci mogą korzystać z usługi, jak chronić ich dane i jak weryfikować wiek. Przy usłudze oferowanej bezpośrednio dziecku na podstawie zgody sprawdzić warunki art. 8.

Podstawy analizy — [RODO, art. 5–9, 12–21, 25–26, 28 i 32](https://eur-lex.europa.eu/eli/reg/2016/679/oj/pol/pdf), [UODO o ustalaniu okresów przechowywania](https://www.uodo.gov.pl/pl/676/4260) i [UODO o informacji i prawach osób](https://uodo.gov.pl/pl/493/2254). [Plan sprawdzenia powiązań i usuwania](06_macierz_sledzenia.md#kontrola-rodo).

## 5.3. Wymagania infrastrukturalne i środowiskowe

| Środowisko | Przeznaczenie | Parametry (rekomendowane) | Uwagi |
|---|---|---|---|
| Produkcyjne | [ ] | [np. 2 × vCPU 4, RAM 8 GB dla API; zarządzana baza PostgreSQL 2 vCPU / 4 GB / 100 GB SSD] | [region UE] |
| Testowe (staging) | [ ] | [ ] | [dane fikcyjne / zanonimizowane] |
| Deweloperskie | [ ] | [np. Docker Compose na stacji roboczej] | |

**Sieć i bezpieczeństwo brzegowe:** [np. TLS 1.2+, reverse proxy / WAF, baza niedostępna z Internetu]
**Monitoring i logowanie:** [co monitorujemy, progi alarmowe — powiązanie z NFR-03]
**Gotowość na automatyzację (CI/CD w cz. 2):** [np. aplikacja konfigurowana zmiennymi środowiskowymi, konteneryzacja]

## 5.4. Polityka backupu i scenariusze awaryjne (Disaster Recovery)

| Parametr | Wartość | Uzasadnienie |
|---|---|---|
| **RPO** (maks. akceptowalna utrata danych) | [np. 15 min] | [np. utrata rezerwacji z dłuższego okresu jest nieakceptowalna dla klienta] |
| **RTO** (maks. czas przywrócenia działania) | [np. 4 h] | [spójne z NFR-03] |
| Kopia pełna | [np. codziennie 2:00, retencja 30 dni] | |
| Kopia przyrostowa / WAL | [np. ciągła archiwizacja co 15 min] | |
| Lokalizacja kopii | [np. inny region UE, szyfrowane] | |
| Test odtworzenia | [np. raz na kwartał, raport] | |

### Scenariusze awaryjne

| ID | Scenariusz | Wykrycie | Reakcja | Czas przywrócenia |
|---|---|---|---|---|
| DR-01 | Awaria serwera aplikacji | [monitoring] | [ ] | [ ] |
| DR-02 | Utrata / uszkodzenie bazy danych | [ ] | [odtworzenie z kopii + WAL] | [≤ RTO] |
| DR-03 | Niedostępność systemu zewnętrznego (np. e-mail, płatności) | [ ] | [kolejkowanie, ponowienia] | [ ] |
