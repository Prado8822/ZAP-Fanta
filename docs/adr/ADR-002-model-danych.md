# ADR-002 — Model danych i współbieżność operacji

| Pole | Wartość |
|---|---|
| Status | **Proponowana** |
| Data przyjęcia | Do ustalenia |
| Autor etapu | Nazar Honcharuk |
| Planowany recenzent | Ivan Karabut |
| Wymagania | [FR-03–05, FR-08–09](../02_wymagania.md#zestawienie), [NFR-02](../02_wymagania.md#nfr-02), [NFR-04](../02_wymagania.md#nfr-04), [NFR-05](../02_wymagania.md#nfr-05) |
| Projekt | [ADR-001](ADR-001-styl-architektury.md) · [C4-02](../03_architektura.md#c4-02) · [ERD-01](../04_dane_i_logika.md#erd-01) · [RI-01–06](../04_dane_i_logika.md#reguly-integralnosci) · [Matryca](../06_macierz_sledzenia.md#powiazania-ri) |

## Kontekst

W [PROC-01](../02_wymagania.md#proc-01) operator może dwukrotnie potwierdzić tę samą płatność. W [PROC-02](../02_wymagania.md#proc-02) dwa urządzenia mogą równocześnie wystąpić o pierwszą zgodę na odtworzenie. Klient powinien zobaczyć w historii jedno prawo z jednym terminem. Ograniczenie liczby seansów na konto, jeśli zostanie przyjęte, obejmie też różne wypożyczenia tego klienta.

## Rozważane warianty

| Kryterium | A — model relacyjny | B — model dokumentowy |
|---|---|---|
| Granice danych | Osobne tabele i FK łączą konta, oferty i zamówienia. Historia wymaga złączeń. | Dokument zamówienia z próbami i prawem upraszcza odczyt całości. Odwołania do konta i oferty trzeba sprawdzać przy zapisie. |
| Ponowne potwierdzenie | Transakcja i ograniczenia unikalności chronią wynik także przy równoległych zapisach. | Warunkowa aktualizacja jednego dokumentu może zapewnić jeden skutek. Unikalność transakcji operatora w wielu zamówieniach wymaga odpowiedniego indeksu lub osobnego rejestru. |
| Pierwsza zgoda i miejsca | Blokada konta porządkuje operacje na różnych wypożyczeniach. Żądania tego samego klienta mogą czekać. | Wersjonowanie dokumentu pozwala wykryć równoczesną aktywację. Wspólna pula miejsc wymaga koordynacji z dokumentem konta, np. transakcji wielodokumentowej. |
| Utrzymanie | Migracje schematu i indeksów wymagają planu. Odtworzenie obejmuje razem powiązane tabele. | Łatwiej rozszerzać opis filmu. Trzeba obsłużyć różne wersje dokumentów i wzrost historii seansów. |

## Rekomendacja

Proponujemy **model relacyjny** w jednej bazie dostępnej tylko dla API. PostgreSQL jest kandydatem. Najważniejsze ograniczenia dotyczą kilku powiązanych obiektów, a nie tylko pojedynczego zamówienia. W tym wariancie da się sprawdzić je lokalnie i wycofać cały nieudany zapis. Wywołania operatora i dostawcy odtwarzania odbywają się poza transakcjami bazy.

### Rozliczenie zamówienia

1. Przy [API-03](../04_dane_i_logika.md#api-03) API najpierw sprawdza klucz ponowienia. Dla nowego zamówienia porównuje warunki pod blokadą oferty i utrwala kwotę oraz walutę (RI-01). Wycofanie oferty korzysta z tej samej blokady i zachowuje powiązaną historię według propozycji RI-06.
2. Przy [API-04](../04_dane_i_logika.md#api-04) API blokuje zamówienie, rozpoznaje ponowienie i sprawdza poprzednią próbę. Nową próbę zapisuje przed zleceniem płatności. Przy nieznanym wyniku najpierw potrzebna jest weryfikacja u operatora.
3. Po uwierzytelnieniu powiadomienia [API-11](../04_dane_i_logika.md#api-11) API blokuje zamówienie, następnie próbę. Ponownie odczytuje stan, porównuje identyfikatory, kwotę i walutę. W jednej transakcji zapisuje pierwsze zgodne potwierdzenie, rozlicza zamówienie i tworzy prawo z pustymi datami aktywacji i wygaśnięcia (RI-02).
4. Druga kopia tego samego wyniku po zwolnieniu blokady zastaje już zapisany skutek. Otrzymuje `204` bez zmiany dat. Unikalność `Rental.order_id` chroni przed drugim prawem. Sprzeczny wynik oznacza konflikt `409` do wyjaśnienia. Błąd zapisu wycofuje całość. Odmowa i brak potwierdzenia nie przyznają prawa.

### Równoczesne żądania odtworzenia

1. API sprawdza sesję i właściciela. W krótkiej transakcji blokuje najpierw konto, potem wypożyczenie. Tę kolejność stosuje również przy zwalnianiu miejsca. Po uzyskaniu blokad ponownie sprawdza właściciela, odczytuje bieżący czas UTC, prawo, termin i seanse konta. Odczyt musi uwzględniać zapisy zatwierdzone w czasie oczekiwania na blokadę.
2. Po wygaśnięciu odmawia dostępu nawet przy powtórzeniu żądania (RI-04). Znana para `(rental_id, request_key)` wskazuje pierwotny seans. Ponowienie nie otwiera zamkniętego seansu ani nie zajmuje kolejnego miejsca. Dla nowego żądania API sprawdza wolne miejsca zgodnie z proponowaną RI-05.
3. Przy pierwszej udanej zgodzie API ustawia obie puste daty i zapisuje seans w tej samej transakcji (RI-03). Odmowa lub wycofanie transakcji pozostawia prawo bez aktywacji. Dopiero po zatwierdzeniu API przekazuje zgodę z terminem dostawcy.
4. Drugie żądanie po uzyskaniu blokady widzi już ustalone daty. Jeśli jest kolejne miejsce, może uzyskać zgodę do tego samego terminu. Przy jednym wolnym miejscu tylko pierwszy zapis się powiedzie. Czas wynosi dokładnie **72 godziny od pierwszej udanej zgody**, również przy zmianie czasu lokalnego.

## Konsekwencje i warunki przyjęcia

- Blokady ograniczają współbieżność w obrębie konta. Przed przyjęciem propozycji trzeba zmierzyć czas decyzji z oczekiwaniem na blokadę (NFR-02), sprawdzić spójność po odtworzeniu (NFR-04) i izolację historii klientów (NFR-05).
- Lokalna transakcja nie gwarantuje pojedynczego obciążenia u operatora ani dostarczenia zgody do odtwarzacza. Trzeba uzgodnić obsługę opóźnionych wyników, utraty odpowiedzi po zapisie i awarii dostawcy oraz sposób przerwania transmisji w chwili wygaśnięcia.
- Do potwierdzenia pozostają wybór silnika i wersji, zasady zmiany ceny oraz wycofania oferty, liczba i sposób liczenia miejsc, rozpoznanie powrotu do seansu i zwalnianie miejsca po zerwaniu połączenia.
