# ADR-004 — Potwierdzenie płatności i uzgadnianie stanu

| Pole | Wartość |
|---|---|
| Status | **Proponowana** |
| Data przyjęcia | Do ustalenia |
| Autor etapu | Ivan Karabut |
| Planowany recenzent | Nazar Honcharuk |
| Wymagania | [FR-04](../02_wymagania.md#fr-04), [FR-09](../02_wymagania.md#fr-09), [RB-02](../02_wymagania.md#rb-02), [CEL-01](../01_karta_projektu.md#cel-01) |
| Projekt | [PROC-01](../02_wymagania.md#proc-01) · [C4-02](../03_architektura.md#c4-02) · [ADR-002](ADR-002-model-danych.md) · [SEQ-01](../04_dane_i_logika.md#seq-01) · [API-11](../04_dane_i_logika.md#api-11) · [Matryca](../06_macierz_sledzenia.md#adr-004) |

## Kontekst

Operator może przyjąć zapłatę, gdy API jest niedostępne. Klient wraca do historii, w której zamówienie nadal czeka na potwierdzenie. Fanta musi odszukać wynik tej samej próby, zanim pozwoli na kolejne obciążenie. Powrót z bramki ani upływ czasu nie dowodzą zapłaty. Prawo do filmu wymaga wiarygodnego potwierdzenia zgodnego z zamówieniem.

## Rozważane warianty

| Kryterium | A — okresowe odpytywanie operatora | B — powiadomienia z kontrolną weryfikacją |
|---|---|---|
| Kiedy klient zobaczy wynik (FR-09) | API pyta o każdą nierozstrzygniętą próbę. Nawet przy sprawnym operatorze wynik czeka do kolejnego odczytu. | Operator wysyła wynik do API-11. Po zapisie jest on dostępny w historii. Przy braku powiadomienia klient czeka na sprawdzenie stanu. |
| Ruch i utrzymanie | Jedna droga pobierania wyniku. Skrócenie odstępu zwiększa liczbę wywołań i ryzyko przekroczenia limitu operatora. | Mniej odczytów, jeśli większość powiadomień dociera na czas. Trzeba utrzymać odbiór zdarzeń i zadanie kontrolne. |
| Awaria i ponowienia (RB-02) | Po restarcie API wznawia odpytywanie na podstawie zapisanych prób. Każdy odczyt może zwrócić wcześniejszy wynik. | Po restarcie API sprawdza zaległe próby. Spóźnione powiadomienie może nadejść równocześnie z odpowiedzią na zapytanie. Oba źródła wymagają wspólnej kontroli zapisu. |
| Zależność od operatora | Wymaga wiarygodnego odczytu stanu na żądanie, również po utracie odpowiedzi na zlecenie. | Wymaga tego samego odczytu oraz możliwości sprawdzenia pochodzenia i integralności powiadomienia. |

## Rekomendacja

Proponujemy **wariant B**. Dla typowej płatności klient może zobaczyć wynik bez czekania na kolejny cykl odpytywania. Jeśli powiadomienie zaginie, moduł Płatność odnajdzie nierozstrzygniętą próbę także po zamknięciu przeglądarki. Obie drogi korzystają z jednego mechanizmu rozliczenia w API. Wariant A pozostaje możliwy, jeśli operator oferuje odczyt stanu, ale nie zapewnia wiarygodnych powiadomień.

1. Przed wysłaniem zlecenia API zapisuje [Payment](../04_dane_i_logika.md#payment) i przekazuje operatorowi `payment_id`. Po utracie odpowiedzi ta referencja pozwala szukać transakcji nawet przy pustym `provider_transaction_id`, o ile operator obsługuje taki odczyt.
2. Po uruchomieniu API i okresowo w tle moduł Płatność wyszukuje w bazie próby `UNKNOWN` i zaległe `PENDING`. Pyta wyłącznie o stan istniejącej próby. Jeśli nie uzyska rozstrzygnięcia, ponawia odczyt z rosnącymi odstępami. Po wyczerpaniu uzgodnionego limitu zgłasza sprawę do wyjaśnienia. Proponujemy zapisywać liczbę odczytów i termin kolejnej kontroli w trwałym harmonogramie zadań API, aby restart nie zerował limitu. Do czasu rozstrzygnięcia blokujemy przyznanie prawa i ponowne obciążenie.
3. Dla obu źródeł API stosuje [RI-02](../04_dane_i_logika.md#ri-02). Po sprawdzeniu wyniku zapisuje rozliczenie i jedno wypożyczenie w tej samej transakcji. Powtórzenie zachowuje wszystkie daty. Dopiero pierwsza udana zgoda na odtworzenie rozpoczyna 72 godziny ([ST-01](../04_dane_i_logika.md#st-01)).

## Konsekwencje i warunki przyjęcia

- Dla [CEL-01](../01_karta_projektu.md#cel-01) mierzymy czas od przyjęcia wiarygodnego potwierdzenia przez API do przyznania prawa. Opóźnienie wykrycia zapłaty może być dłuższe. Proponujemy osobno monitorować wiek najstarszej nierozstrzygniętej próby i liczbę konfliktów.
- Przed przyjęciem decyzji trzeba sprawdzić [ZAL-02](../01_karta_projektu.md#zal-02), zwłaszcza wyszukiwanie po `payment_id` i znaczenie odpowiedzi „brak transakcji”. Bez wiarygodnego odczytu potrzebne jest wyjaśnienie z operatorem. Sama lokalna unikalność wypożyczenia nie chroni przed ponownym obciążeniem u operatora.
- Do uzgodnienia pozostają uwierzytelnianie, limity i terminy odczytów, sposób obsługi zgłoszeń, zasady dopuszczania kolejnej próby i rozliczenie potwierdzenia po anulowaniu. Konflikt wymaga wyjaśnienia przed zmianą prawa lub ewentualnym zwrotem.
