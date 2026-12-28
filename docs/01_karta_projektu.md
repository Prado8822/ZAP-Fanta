# 1. Karta Projektu i Uzasadnienie Biznesowe

<!--
Właściciel wiodący: Project Manager. Termin: v0.5 (48 h przed Zjazdem 2).
Minimum: 4–6 modułów In-Scope; ≥ 3 pozycje Out-of-Scope; interesariusze: sponsor, użytkownicy końcowi,
administrator + ≥ 1 zewnętrzny; RACI dla wszystkich rozdziałów × wszystkich członków, dokładnie jedno "A" w wierszu.
Typowe błędy: cel = opis funkcji ("system pozwala…") zamiast korzyści biznesowej; brak mierników sukcesu;
Out-of-Scope pusty lub banalny; RACI z kilkoma "A" w wierszu.
-->

## 1.1. Cel wdrożenia i korzyści biznesowe klienta

**Nazwa robocza systemu** — System internetowej wypożyczalni filmów z dostępem na 72 godziny.

**Zamawiający** — niewielki, fikcyjny operator VOD. W jego imieniu decyzje dotyczące zakresu podejmuje prowadzący zajęcia. Z wypożyczalni korzystają widzowie i redaktorzy katalogu.

**Problem do potwierdzenia z zamawiającym**

Po dokonaniu płatności widz nie wie, czy może już uruchomić film i od kiedy biegnie czas wypożyczenia. Gdy potwierdzenie się opóźnia, widz może zapłacić ponownie za to samo zamówienie. Aby wyjaśnić zgłoszenie, pracownik ręcznie sprawdza, czy wypożyczalnia otrzymała zapłatę i przyznała dostęp do filmu. W tym czasie widz czeka na rozstrzygnięcie sprawy.

**Cel biznesowy**

Operator chce ograniczyć liczbę zgłoszeń dotyczących terminu wypożyczenia i czas poświęcany na ręczną weryfikację płatności. Klient ma samodzielnie sprawdzić, czy zamówienie jest opłacone i ile czasu zostało na oglądanie. Rozpoczęcie odliczania przy pierwszej zgodzie na odtworzenie pozwoli widzowi wykorzystać pełne 72 godziny.

**Proponowany miernik** — liczba zgłoszeń dotyczących terminu na 100 wypożyczeń. Proponujemy porównać pierwszy pełny miesiąc po wdrożeniu z ostatnim pełnym miesiącem przed wdrożeniem. Zespół zakłada spadek z 12 do najwyżej 4 zgłoszeń na 100 wypożyczeń. Obie wartości wymagają potwierdzenia przez zamawiającego.

<!-- Tabela robocza do uzupełnienia w kolejnej wersji karty.
| ID | Miernik | Wartość obecna | Wartość docelowa | Sposób pomiaru |
|---|---|---|---|---|
| CEL-01 | [np. średni czas obsługi zgłoszenia] | [np. 3 dni] | [np. ≤ 1 dzień] | [np. raport z systemu, po 3 miesiącach] |
| CEL-02 | [ ] | [ ] | [ ] | [ ] |
| CEL-03 | [ ] | [ ] | [ ] | [ ] |
-->

## 1.2. Identyfikacja interesariuszy

Właściciel wypożyczalni ocenia korzyści biznesowe. Widz wybiera film i korzysta z wypożyczenia, a redakcja odpowiada za ofertę. Administrator utrzymuje system. Operator płatności przekazuje wynik transakcji, a zewnętrzny dostawca odtwarzania przesyła film. Do uzgodnienia pozostają zakres odpowiedzialności dostawców i sposób wyjaśniania awarii.

<!-- Tabela robocza do uzupełnienia w kolejnej wersji karty.
| ID | Interesariusz | Typ (wewn./zewn.) | Rola wobec systemu | Potrzeby / oczekiwania | Wpływ (N/Ś/W) | Zainteresowanie (N/Ś/W) |
|---|---|---|---|---|---|---|
| INT-01 | [Sponsor — np. dyrektor ds. operacyjnych] | wewn. | finansuje, akceptuje odbiór | [ ] | W | Ś |
| INT-02 | [Użytkownik końcowy — np. klient] | zewn. | korzysta z systemu | [ ] | Ś | W |
| INT-03 | [Pracownik obsługi] | wewn. | korzysta z systemu | [ ] | Ś | W |
| INT-04 | [Administrator systemu] | wewn. | utrzymuje, nadaje uprawnienia | [ ] | Ś | Ś |
| INT-05 | [Interesariusz zewnętrzny — np. dostawca usługi płatności, urząd, IOD] | zewn. | [ ] | [ ] | [ ] | [ ] |
-->

## 1.3. Zakres systemu

Jedno zamówienie dotyczy wypożyczenia jednego filmu. [Matryca śledzenia](06_macierz_sledzenia.md#granice-mvp) pokazuje, jak wynik pracy każdego modułu trafia do kolejnego i gdzie kończy się odpowiedzialność wypożyczalni.

### In-Scope (co wchodzi w skład realizowanego projektu)

| ID | Moduł / obszar | Opis (1–2 zdania) |
|---|---|---|
| MOD-01 | <a name="mod-01"></a>Konto | Gość rejestruje konto. Po zalogowaniu klient uzyskuje dostęp do własnych zamówień i wypożyczeń, a redaktor katalogu do narzędzi publikacji. |
| MOD-02 | <a name="mod-02"></a>Katalog | Gość lub klient wyszukuje pojedynczy film i sprawdza jego opis oraz cenę wypożyczenia przed złożeniem zamówienia. |
| MOD-03 | <a name="mod-03"></a>Zamówienie | Zalogowany klient zamawia wybrany film po cenie z oferty. Na swoim koncie sprawdza stan zamówienia, historię wypożyczeń i pozostały czas dostępu. |
| MOD-04 | <a name="mod-04"></a>Płatność | System wiąże potwierdzenie od operatora płatności z zamówieniem. Po potwierdzeniu zapłaty klient uzyskuje prawo do uruchomienia filmu. |
| MOD-05 | <a name="mod-05"></a>Odtwarzanie | System sprawdza prawo klienta do wybranego filmu i udziela zgody na odtworzenie lub odmawia dostępu. Za transmisję odpowiada zewnętrzny dostawca. |
| MOD-06 | <a name="mod-06"></a>Redakcja | Redaktor katalogu publikuje ofertę filmu z opisem i ceną wypożyczenia. Opublikowaną ofertę można wyszukać i zamówić. |

**Początek i koniec wypożyczenia**

Okres 72 godzin rozpoczyna się w chwili, gdy system po raz pierwszy zezwoli klientowi na odtworzenie filmu w ramach danego wypożyczenia. Potwierdzenie płatności i odmowa dostępu nie uruchamiają odliczania. Kolejne zgody zachowują pierwotny termin wygaśnięcia. Po upływie 72 godzin system odmawia dalszego dostępu w ramach tego wypożyczenia.

### Out-of-Scope (funkcjonalności świadomie wyłączone z realizacji)

| ID | Wyłączenie | Uzasadnienie |
|---|---|---|
| OUT-01 | <a name="out-01"></a>Zakup filmu na stałe | Każde wypożyczenie ma ograniczony czas dostępu. Sprzedaż bezterminowych praw wymagałaby odrębnych licencji i zasad rozliczeń. |
| OUT-02 | <a name="out-02"></a>Abonamenty i seriale | Oferta obejmuje pojedynczy film i jednorazową opłatę. Abonamenty wymagają obsługi okresów rozliczeniowych, a seriale podziału na sezony i odcinki. |
| OUT-03 | <a name="out-03"></a>Własna transmisja wideo, DRM i transkodowanie | Wypożyczalnia sprawdza prawo do odtworzenia. Przygotowanie, zabezpieczenie i przesyłanie materiału należą do dostawcy odtwarzania. |
| OUT-04 | <a name="out-04"></a>Samodzielne rozliczanie transakcji przez wypożyczalnię, automatyczne zwroty i moduł obsługi zgłoszeń | Transakcję rozlicza operator płatności. Przypadki sporne wymagają odrębnej procedury po stronie wypożyczalni. |
| OUT-05 | <a name="out-05"></a>Natywne aplikacje mobilne i oglądanie offline | Kontrola czasu dostępu odbywa się online. Oglądanie pobranej kopii wymagałoby dodatkowego mechanizmu wygaszania uprawnień na urządzeniu. |

### Założenia i ograniczenia

**Pytania otwarte do zamawiającego**

- **Płatność (MOD-03, MOD-04).** Jakie potwierdzenie i jaka kwota wystarczają do uznania zamówienia za opłacone? Jak rozliczyć opóźnione lub powtórzone potwierdzenie, wpłatę po anulowaniu i ewentualny zwrot?
- **Pierwszy seans (MOD-05).** Jak długo po zapłacie można czekać z pierwszym uruchomieniem? Jak postąpić w razie awarii dostawcy, jeśli system udzielił już zgody, a film się nie uruchomił?
- **Równoczesne oglądanie (MOD-05).** Czy limit dotyczy urządzeń, czy aktywnych seansów na koncie? Kiedy zwolnić miejsce po przerwaniu połączenia?
- **Oferta (MOD-02, MOD-03, MOD-06).** Kto zatwierdza cenę i co dzieje się z opłaconym dostępem po wycofaniu oferty?

**Założenia robocze do potwierdzenia**

- Klient może czekać na pierwsze uruchomienie bez odrębnego limitu czasu.
- System zapisuje cenę z chwili złożenia zamówienia i sprawdza, czy operator potwierdził zapłatę tej kwoty.
- Jeśli wynik płatności jest nieznany, system sprawdza stan transakcji u operatora przed kolejną próbą obciążenia klienta.

<!-- Tabela robocza do uzupełnienia w kolejnej wersji karty.
| ID | Rodzaj | Treść | Status |
|---|---|---|---|
| ZAL-01 | założenie | [np. użytkownicy wewnętrzni logują się kontem firmowym (SSO)] | do potwierdzenia z Zamawiającym |
| OGR-01 | ograniczenie | [np. dane przechowywane wyłącznie na terenie UE] | potwierdzone |
-->

### Ryzyka projektowe

Z zamawiającym trzeba ocenić dwa ryzyka. Opóźnione potwierdzenie płatności może doprowadzić do ponownego obciążenia klienta. Awaria dostawcy po udzieleniu zgody na odtworzenie może skrócić czas dostępny na obejrzenie filmu.

<!-- Tabela robocza do uzupełnienia w kolejnej wersji karty.
| ID | Ryzyko | Prawdopodobieństwo (N/Ś/W) | Wpływ (N/Ś/W) | Reakcja | Właściciel |
|---|---|---|---|---|---|
| R-01 | [ ] | [ ] | [ ] | [ ] | [ ] |
| R-02 | [ ] | [ ] | [ ] | [ ] | [ ] |
| R-03 | [ ] | [ ] | [ ] | [ ] | [ ] |
-->

## 1.4. Skład zespołu projektowego i macierz odpowiedzialności (RACI)

| Imię i nazwisko | Rola w zespole Fanta | Login GitHub | Odpowiedzialność za kompletność dokumentacji |
|---|---|---|---|
| Ivan Karabut | Project Manager (PM), analityk biznesowy | [@Prado8822](https://github.com/Prado8822) | Dokument zbiorczy oraz rozdziały 1 i 2 |
| Nazar Honcharuk | Architekt systemu, projektant danych i bezpieczeństwa | [@OwenSide](https://github.com/OwenSide) | Rozdziały 3–6 i rejestr decyzji architektonicznych (ADR) |

**Wstępna macierz RACI**

R oznacza wykonawcę, A osobę odpowiedzialną za wynik zadania, C osobę konsultowaną, a I osobę informowaną. Właściciel rozdziału dba o spójność całości, nawet gdy za część prac odpowiada drugi członek zespołu.

| Zadanie lub produkt | Ivan Karabut | Nazar Honcharuk |
|---|:---:|:---:|
| Harmonogram, zadania, kontakt z zamawiającym i wydania | A/R | C |
| Rozdz. 1 — cel, zakres i podział odpowiedzialności | A/R | C |
| Rozdz. 2 — historie użytkowników i procesy | A/R | R |
| Rozdz. 2 — aktorzy i wymagania niefunkcjonalne | C | A/R |
| Rozdz. 3 — architektura i ADR | R | A/R |
| Rozdz. 4 — model danych, słownik i API | R | A/R |
| Rozdz. 4 — sekwencje i stany | A/R | C |
| Rozdz. 5 — uwierzytelnianie, uprawnienia i ochrona danych | R | A/R |
| Rozdz. 5 — środowiska i przywracanie działania systemu po awarii | A/R | C |
| Rozdz. 6 — aktualizacja powiązań i końcowa kontrola spójności | R | A/R |
| Integracja dokumentu i przygotowanie PDF | A/R | R |
| Przygotowanie protokołu odbioru | C | A/R |
| Odbiór po stronie wykonawcy | A/R | I |

Obaj członkowie zespołu piszą dokumentację. Autor zmiany aktualizuje powiązania w rozdziale 6, a druga osoba recenzuje zmianę w ciągu 48 godzin. Zespół ustali jeszcze kanał komunikacji, terminy spotkań i zasady zastępstw.
