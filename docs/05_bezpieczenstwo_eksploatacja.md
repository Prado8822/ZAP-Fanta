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

**Do uzgodnienia** pozostają format loginu, progi ograniczania prób, czasy sesji i wyzwania, nadawanie roli oraz procedura wydawania i wymiany klucza. Szczegółową macierz operacji API opracujemy po uzupełnieniu kontraktów.

Zalecenia techniczne OWASP — [logowanie](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html), [ochrona haseł](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [drugi składnik](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html), [sesje](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) i [ochrona przed CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).

## 5.2. Ochrona danych osobowych i zgodność z regulacjami (RODO)

| Kategoria danych | Przykłady pól | Cel przetwarzania | Podstawa prawna (art. 6 RODO) | Okres przechowywania | Kto ma dostęp |
|---|---|---|---|---|---|
| Dane identyfikacyjne klienta | imię, nazwisko, e-mail, telefon | realizacja rezerwacji | art. 6 ust. 1 lit. b (umowa) | [np. 3 lata od ostatniej aktywności] | Pracownik, Administrator |
| Dane rozliczeniowe | [ ] | [ ] | [art. 6 ust. 1 lit. c (obowiązek prawny)] | [np. 5 lat — przepisy podatkowe] | [ ] |
| Logi audytowe | identyfikator użytkownika, IP, czas | bezpieczeństwo | [art. 6 ust. 1 lit. f (uzasadniony interes)] | [ ] | Administrator |

**Realizacja praw osób, których dane dotyczą:** [dostęp, sprostowanie, usunięcie / anonimizacja, przenoszenie — jak system je obsługuje]
**Środki techniczne:** [szyfrowanie w spoczynku i w transmisji, pseudonimizacja, minimalizacja danych, rejestr dostępu]
**Dane szczególnych kategorii (art. 9) / dane dzieci:** [czy występują; jeśli tak — dodatkowe zabezpieczenia]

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
