# ADR-003 — Logowanie i unieważnianie sesji

| Pole | Wartość |
|---|---|
| Status | **Proponowana** |
| Data przyjęcia | Do ustalenia |
| Autor etapu | Nazar Honcharuk |
| Planowany recenzent | Ivan Karabut |
| Wymagania | [FR-02](../02_wymagania.md#fr-02), [FR-06](../02_wymagania.md#fr-06), [NFR-06](../02_wymagania.md#nfr-06) |
| Projekt | [C4-01](../03_architektura.md#c4-01) · [C4-02](../03_architektura.md#c4-02) · [Model sesji](../05_bezpieczenstwo_eksploatacja.md#sesja-logowania) · [Matryca](../06_macierz_sledzenia.md#adr-003) |

## Kontekst

Gość może sam założyć konto klienta. Redaktor otrzymuje uprawnienia do publikacji w odrębnym trybie. W obu przypadkach API musi rozpoznać właściciela sesji i zablokować dalsze użycie jej identyfikatora po wylogowaniu. Dla redaktora proponujemy dodatkowo potwierdzenie drugim składnikiem przed udostępnieniem formularza i operacji publikacji.

## Rozważane warianty

| Kryterium | A — konta lokalne w module Konto | B — zewnętrzny dostawca tożsamości (OpenID Connect) |
|---|---|---|
| Rejestracja i rola | API chroni unikalność loginu i przypisuje rolę klienta w jednym zapisie. | Fanta wiąże parę identyfikatorów wystawcy i użytkownika (`iss`, `sub`) z jednym kontem lokalnym. Nadal sama nadaje role i sprawdza własność zamówień. |
| Drugi składnik | Fanta odpowiada za powiązanie klucza z redaktorem, weryfikację i odzyskiwanie dostępu. | Można wykorzystać obsługę drugiego składnika u dostawcy. API musi potrafić potwierdzić wymaganą metodę dla konkretnego logowania. Bez potwierdzenia odmawia dostępu. |
| Wylogowanie i blokada | API unieważnia bieżącą sesję lub wszystkie sesje konta we wspólnym rejestrze. | Wylogowanie z Fanta kończy sesję lokalną. Przy aktywnej sesji dostawcy kolejne logowanie może nie wymagać ponownego podania danych. Trzeba uzgodnić zakres wylogowania i przekazywanie blokad. |
| Utrzymanie i awarie | Zespół utrzymuje ochronę haseł i sesji. Awaria rejestru uniemożliwia potwierdzenie dostępu. | Mniej obsługi poświadczeń w Fanta. Dochodzą integracja, warunki usługi i zależność nowych logowań od dostępności dostawcy. |

## Rekomendacja

Dla MVP proponujemy **wariant A z sesją po stronie serwera**. Jeden moduł Konto obsługuje wspólny formularz dla dwóch ról. API już korzysta z [Account](../04_dane_i_logika.md#account) przy kontroli właściciela i publikacji. Może sprawdzić w tej samej bazie aktualny status konta i odwołanie sesji przed kolejną operacją. Nie uzgodniono wspólnego logowania z inną usługą ani dostawcy, który potwierdzi drugi składnik redaktora.

## Konsekwencje i warunki przyjęcia

- **C4-01.** W wariancie A użytkownik loguje się w Fanta. W wariancie B do kontekstu dochodzi zewnętrzny dostawca, który uwierzytelnia klienta i redaktora oraz potwierdza tożsamość dla Fanta.
- **C4-02.** W wariancie A Web obsługuje formularz, API weryfikuje składniki, a baza przechowuje techniczne dane logowania i sesji. W wariancie B przeglądarka przechodzi do dostawcy przez HTTPS i wraca z kodem do API. API wymienia kod przez HTTPS, weryfikuje odpowiedź i zakłada lokalną sesję. Rejestr sesji pozostaje potrzebny w obu wariantach.
- **Koszt wyboru.** Każde chronione żądanie wymaga sprawdzenia sesji. Trzeba dobrać i utrzymywać biblioteki, sprawdzić procedurę odzyskiwania konta oraz wykluczyć przywrócenie odwołanych sesji po odtworzeniu bazy. Dane techniczne należy oddzielić od [PlaybackSession](../04_dane_i_logika.md#playback-session).
- **Przed przyjęciem** uzgodnić zasady nadawania roli, obsługę utraty klucza, limity czasu i [próby kontrolne](../05_bezpieczenstwo_eksploatacja.md#kontrola-logowania). Wrócić do wariantu B, jeśli operator wymaga wspólnego logowania lub nie może utrzymywać obsługi poświadczeń i odzyskiwania kont.

Punkty odniesienia dla wariantu B — [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html) i [wylogowanie inicjowane przez aplikację](https://openid.net/specs/openid-connect-rpinitiated-1_0.html).
