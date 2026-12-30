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

Operator chce skrócić oczekiwanie na dostęp po zapłacie i ograniczyć liczbę pytań o termin wygaśnięcia wypożyczenia. Widz ma samodzielnie sprawdzić, kiedy może uruchomić film i ile czasu pozostało na oglądanie. Redakcja chce rzadziej poprawiać błędne ceny już opublikowanych ofert.

Wypożyczalnia przyznaje prawo do uruchomienia filmu po potwierdzeniu zapłaty. Klient może zacząć oglądać później. O tym, kiedy upłyną 72 godziny, decyduje pierwsza zgoda na odtworzenie danego wypożyczenia. [Przykład w matrycy](06_macierz_sledzenia.md#granica-czasu) pokazuje te zdarzenia na jednej osi czasu.

### Jak ocenić korzyści

**Hipotezy do potwierdzenia z zamawiającym.** Zespół proponuje poniższe wartości bazowe, cele i zasady pomiaru. Zamawiający nie przekazał jeszcze wyników pomiarów. Porównamy ostatni pełny miesiąc przed wdrożeniem z pierwszym pełnym miesiącem po wdrożeniu, stosując w obu okresach te same definicje.

| ID | Miernik | Baza (hipoteza) | Cel (hipoteza) | Źródło i sposób pomiaru |
|---|---|---:|---:|---|
| CEL-01 | <a name="cel-01"></a>Odsetek zamówień, dla których klient uzyskał prawo do uruchomienia filmu w ciągu 60 s od potwierdzenia zapłaty | 80% | ≥ 99% | Z rejestru płatności i rejestru wypożyczeń pobieramy czas pierwszego potwierdzenia zapłaty i czas przyznania prawa dla tego samego zamówienia. Liczbę zamówień z czasem oczekiwania od 0 do 60 s dzielimy przez liczbę zamówień z potwierdzoną zapłatą i mnożymy przez 100%. |
| CEL-02 | <a name="cel-02"></a>Liczba zgłoszeń dotyczących początku lub końca dostępu na 100 wypożyczeń | 12 | ≤ 4 | Właściciel wypożyczalni klasyfikuje zgłoszenia w rejestrze prowadzonym poza systemem. Liczbę takich zgłoszeń przyjętych w miesiącu dzielimy przez liczbę praw do uruchomienia filmu przyznanych w tym miesiącu i mnożymy przez 100. Kolejne wiadomości w jednej sprawie liczymy raz. |
| CEL-03 | <a name="cel-03"></a>Odsetek ofert, których ceny nie trzeba było poprawiać po publikacji | 85% | ≥ 98% | Na podstawie zapisów redakcji liczymy oferty opublikowane po raz pierwszy w danym miesiącu. Liczbę ofert bez korekty błędnej ceny w ciągu 7 dni od publikacji dzielimy przez liczbę wszystkich tych ofert i mnożymy przez 100%. Planowe zmiany ceny pomijamy przy liczeniu korekt. |

W CEL-01 o przypisaniu do miesiąca decyduje pierwsze potwierdzenie zapłaty. Powtórne powiadomienie o tej samej transakcji nie zwiększa liczby zamówień. Jeżeli po upływie 60 s klient nadal czeka na przyznanie prawa, zamówienie pozostaje tylko w mianowniku. Pomiar kończy się przy przyznaniu prawa, nawet jeśli klient uruchomi film dopiero następnego dnia.

W CEL-03 zamykamy pomiar 7 dni po ostatniej publikacji w miesiącu. Do uzgodnienia z redakcją pozostaje źródło danych o przyczynach korekt. Opcjonalny [dziennik redaktora](02_wymagania.md#fr-14) obejmuje tylko własne publikacje i sam nie wystarczy do obliczenia wskaźnika.

Przy zerowym mianowniku lub braku porównywalnych zapisów oznaczamy wynik danego miernika jako „brak danych”. [Matryca śledzenia](06_macierz_sledzenia.md#cele-biznesowe) wskazuje, kto dostarcza dane i jak zweryfikować każdy miernik.

| Cel | Który moment procesu sprawdzamy? | Przykład weryfikacji |
|---|---|---|
| [CEL-01](#cel-01) | W [PROC-01](02_wymagania.md#proc-01) mierzymy czas od potwierdzenia zapłaty do przyznania prawa. | [FR-04](06_macierz_sledzenia.md#wiersz-fr-04) określa wynik płatności. [NFR-03](06_macierz_sledzenia.md#wiersz-nfr-03) pozwala osobno ocenić dostępność informacji o tym wyniku. |
| [CEL-02](#cel-02) | W [PROC-02](02_wymagania.md#proc-02) pierwsza zgoda wyznacza termin, który klient sprawdza w historii wypożyczeń. | [FR-09](06_macierz_sledzenia.md#wiersz-fr-09) określa widoczne dane. [NFR-07](06_macierz_sledzenia.md#wiersz-nfr-07) sprawdza, czy klient odczyta pozostały czas bez pomocy. |
| [CEL-03](#cel-03) | W [PROC-03](02_wymagania.md#proc-03) redaktor katalogu podaje cenę, którą po publikacji zobaczy widz. | [FR-07](06_macierz_sledzenia.md#wiersz-fr-07) obejmuje kontrolę danych oferty. [NFR-06](06_macierz_sledzenia.md#wiersz-nfr-06) proponuje dodatkowe zabezpieczenie dostępu do publikacji. |

## 1.2. Identyfikacja interesariuszy

Podział na interesariuszy wewnętrznych i zewnętrznych odnosimy do firmy prowadzącej wypożyczalnię. Oceny wpływu na zakres i zainteresowania wynikiem są wstępne. N oznacza poziom niski, Ś średni, a W wysoki.

| ID | Interesariusz | Typ | Rola wobec systemu | Potrzeby i oczekiwania | Wpływ | Zainteresowanie |
|---|---|---|---|---|:---:|:---:|
| INT-01 | <a name="int-01"></a>Właściciel wypożyczalni (sponsor) | wewn. | Ustala zakres, zatwierdza mierniki i ocenia wynik wdrożenia. | Chce znać skalę opóźnień i liczbę spraw wymagających ręcznej obsługi. | W | W |
| INT-02 | <a name="int-02"></a>Widzowie | zewn. | Gość wyszukuje film, a klient zamawia go i korzysta z wypożyczenia. | Chcą znać cenę, wynik płatności i dokładny termin wygaśnięcia dostępu. | Ś | W |
| INT-03 | <a name="int-03"></a>Redakcja katalogu | wewn. | Redaktor katalogu publikuje oferty filmów. | Chce sprawdzić cenę przed publikacją i odróżnić korektę błędu od planowej zmiany ceny. | Ś | W |
| INT-04 | <a name="int-04"></a>Administrator infrastruktury | wewn. | Utrzymuje usługę i diagnozuje awarie. | Potrzebuje zapisów zdarzeń, aby ustalić, na którym etapie wystąpiło opóźnienie. | Ś | W |
| INT-05 | <a name="int-05"></a>Operator płatności | zewn. | Rozlicza transakcję i przekazuje jej wynik. | Potrzebuje jednoznacznego powiązania transakcji z zamówieniem i zasad ponawiania powiadomień. | W | Ś |
| INT-06 | <a name="int-06"></a>Dostawca odtwarzania | zewn. | Przesyła film na podstawie zgody wypożyczalni. | Potrzebuje identyfikatora filmu, terminu ważności zgody i zasad postępowania przy awarii. | W | Ś |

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

| ID | Rodzaj | Treść | Status i sposób weryfikacji |
|---|---|---|---|
| ZAL-01 | <a name="zal-01"></a>Założenie | Po zapłacie klient może czekać na pierwszą zgodę na odtworzenie bez odrębnego limitu czasu. | Do potwierdzenia z zamawiającym na przykładzie filmu uruchamianego kilka dni po zapłacie. |
| ZAL-02 | <a name="zal-02"></a>Założenie | Operator płatności przekazuje wynik transakcji i umożliwia sprawdzenie jej stanu, gdy powiadomienie się opóźnia. | Do sprawdzenia z operatorem na przykładzie brakującego i powtórzonego powiadomienia. |
| ZAL-03 | <a name="zal-03"></a>Założenie | Dostawca odtwarzania potrafi zakończyć dostęp w chwili wygaśnięcia wypożyczenia, również w trakcie seansu. | Do potwierdzenia w specyfikacji dostawcy i na przykładzie seansu trwającego w chwili wygaśnięcia. |
| OGR-01 | <a name="ogr-01"></a>Ograniczenie | W MVP widz i redaktor korzystają z wypożyczalni online w przeglądarce. | Przyjęte w zakresie MVP. Aplikacje natywne i oglądanie offline są poza zakresem zgodnie z OUT-05. |
| OGR-02 | <a name="ogr-02"></a>Ograniczenie | Ceny ofert i płatności są wyrażone wyłącznie w PLN. | Propozycja do uzgodnienia z zamawiającym i operatorem płatności. |

<a name="pytania"></a>**Pytania otwarte do zamawiającego**

- **Płatność (MOD-03, MOD-04).** Jakie potwierdzenie i jaka kwota wystarczają do uznania zamówienia za opłacone? Czy przed kolejną próbą obciążenia klienta trzeba sprawdzić wynik poprzedniej transakcji? Jak rozliczyć opóźnione lub powtórzone potwierdzenie, wpłatę po anulowaniu i ewentualny zwrot?
- **Pierwszy seans (MOD-05).** Jak długo po zapłacie można czekać z pierwszym uruchomieniem? Jak postąpić w razie awarii dostawcy, jeśli system udzielił już zgody, a film się nie uruchomił?
- **Równoczesne oglądanie (MOD-05).** Czy limit dotyczy urządzeń, czy aktywnych seansów na koncie? Kiedy zwolnić miejsce po przerwaniu połączenia?
- **Oferta (MOD-02, MOD-03, MOD-06).** Jak rozpoznać tę samą ofertę i odróżnić filmy o identycznym tytule? Kto zatwierdza cenę? Czy wiążąca jest cena z chwili złożenia zamówienia? Co dzieje się z opłaconym dostępem po wycofaniu oferty?
- **Konta i jakość usługi.** Jak identyfikować konto i kto nadaje uprawnienia redaktora? Czy przyjąć [drugi składnik logowania](02_wymagania.md#nfr-06)? Jakie obciążenie, czasy odpowiedzi i warunki odtworzenia danych przyjąć do [testów jakości](06_macierz_sledzenia.md#powiazania-nfr)?

### Ryzyka projektowe

Poniższe oceny prawdopodobieństwa i wpływu to wstępne szacunki zespołu w skali N, Ś, W z rozdziału 1.2. Właściciel ryzyka odpowiada za reakcję i sprawdzenie jej skuteczności.

| ID | Ryzyko i skutek | Prawdopodobieństwo | Wpływ | Reakcja | Właściciel |
|---|---|:---:|:---:|---|---|
| R-01 | <a name="r-01"></a>Opóźnienie odpowiedzi zamawiającego może prowadzić do sprzecznych reguł w wymaganiach i modelach. | Ś | W | Zapisać pytanie w Issue, wskazać dotknięte wymagania i oznaczyć założenia. Po odpowiedzi sprawdzić je w karcie i matrycy. | Ivan Karabut |
| R-02 | <a name="r-02"></a>Obaj członkowie zespołu mogą potrzebować tego samego komputera w czasie przeznaczonym na recenzję. | Ś | Ś | Uzgodnić oddzielne godziny pracy autora i recenzenta. Przed przekazaniem komputera sprawdzić stan właściwej kopii i termin recenzji. | Nazar Honcharuk |
| R-03 | <a name="r-03"></a>Braki w dokumentacji dostawców utrudnią rozstrzygnięcie, czy ponowienie płatności grozi podwójnym obciążeniem lub czy po awarii można wznowić seans. | Ś | W | Uzgodnić z dostawcami przykłady komunikatów. Prześledzić brak odpowiedzi, powtórne potwierdzenie i awarię po pierwszej zgodzie. | Nazar Honcharuk |
| R-04 | <a name="r-04"></a>Przy eksporcie do PDF szerokie tabele lub diagramy mogą zostać obcięte. | Ś | Ś | Próbnie wyeksportować dokument, sprawdzić podziały stron i czytelność najdłuższej tabeli oraz największego diagramu. Po poprawkach powtórzyć kontrolę. | Ivan Karabut |

### Słownik pojęć

<a name="slownik"></a>W rozdziałach 1 i 2 zamawiającym jest operator VOD. Słowo „klient” oznacza rolę [ACT-02](02_wymagania.md#act-02). Określenie „widz” obejmuje gościa i klienta, a „redaktor” oznacza redaktora katalogu [ACT-03](02_wymagania.md#act-03).

| Pojęcie | Znaczenie w wypożyczalni |
|---|---|
| Oferta | Opis filmu i cena jednego wypożyczenia publikowane przez redaktora katalogu. |
| Zamówienie | Wybór jednej oferty przez zalogowanego klienta. Zamówienie wskazuje film i kwotę do zapłaty. |
| Stan zamówienia | Po złożeniu zamówienie jest nieopłacone. Po potwierdzeniu zapłaty jest opłacone. Gdy brakuje odpowiedzi operatora, w historii widnieje „bez potwierdzenia zapłaty” z informacją o nieznanym wyniku. |
| Wynik płatności | Operator potwierdził zapłatę, odrzucił płatność lub jeszcze nie odpowiedział. Odrzucenie i brak odpowiedzi mają różne znaczenie, ale w obu przypadkach klient nie uzyskuje prawa do filmu. |
| Potwierdzenie zapłaty | Informacja od operatora płatności, na podstawie której wypożyczalnia uznaje zamówienie za opłacone. |
| Wypożyczenie | Prawo konkretnego klienta do uruchomienia filmu przyznane po potwierdzeniu zapłaty. Odrzucona płatność nie daje tego prawa. |
| Zgoda na odtworzenie | Pozytywny wynik sprawdzenia prawa przy próbie uruchomienia filmu. Pierwsza zgoda aktywuje wypożyczenie i wyznacza termin wygaśnięcia za 72 godziny. |
| Termin dostępności oferty | Określa, do kiedy można złożyć nowe zamówienie. Wpływ wycofania oferty na wcześniejsze wypożyczenia wymaga uzgodnienia według [RB-06](02_wymagania.md#rb-06). |
| Termin wygaśnięcia dostępu | Dostęp wygasa dokładnie 72 godziny po pierwszej zgodzie na odtworzenie, również w trakcie seansu. |
| Seans | Oglądanie filmu po uzyskaniu zgody. Kilka seansów w ramach jednego wypożyczenia ma wspólny termin wygaśnięcia. |

## 1.4. Skład zespołu projektowego i macierz odpowiedzialności (RACI)

| Imię i nazwisko | Rola w zespole Fanta | Login GitHub | Odpowiedzialność za kompletność dokumentacji |
|---|---|---|---|
| Ivan Karabut | Project Manager (PM), analityk biznesowy | [@Prado8822](https://github.com/Prado8822) | Dokument zbiorczy oraz rozdziały 1 i 2 |
| Nazar Honcharuk | Architekt systemu, projektant danych i bezpieczeństwa | [@OwenSide](https://github.com/OwenSide) | Rozdziały 3–6 i rejestr decyzji architektonicznych (ADR) |

<a name="raci"></a>**Macierz RACI**

R oznacza wykonawcę, A osobę odpowiedzialną za wynik zadania, C osobę konsultowaną, a I osobę informowaną. Zapis A/R oznacza, że ta sama osoba wykonuje zadanie i odpowiada za wynik. Właściciel rozdziału dba o spójność całości, nawet gdy za część prac odpowiada drugi członek zespołu.

| Zadanie lub produkt | Ivan Karabut | Nazar Honcharuk |
|---|:---:|:---:|
| Harmonogram, dostępy, Issues, kontakt z zamawiającym i wydania | A/R | C |
| Rozdz. 1 — karta projektu, słownik pojęć i RACI | A/R | C |
| Rozdz. 2 — historie użytkowników i procesy | A/R | R |
| Rozdz. 2 — aktorzy i wymagania niefunkcjonalne | C | A/R |
| Rozdz. 3 — architektura i ADR | R | A/R |
| Rozdz. 4 — model danych, słownik danych i API | R | A/R |
| Rozdz. 4 — sekwencje i stany | A/R | C |
| Rozdz. 5 — uwierzytelnianie, uprawnienia i ochrona danych | R | A/R |
| Rozdz. 5 — środowiska i przywracanie działania systemu po awarii | A/R | C |
| Rozdz. 6 — aktualizacja powiązań i końcowa kontrola spójności | R | A/R |
| Makiety, integracja dokumentu i przygotowanie PDF | A/R | R |
| Recenzje i koordynacja poprawek | A/R | R |
| Przygotowanie prezentacji | R | A/R |
| Obrona projektu | A/R | R |
| Przygotowanie protokołu odbioru | C | A/R |
| Odbiór po stronie wykonawcy | A/R | I |

### Zasady współpracy

Obaj członkowie zespołu przygotowują dokumentację. Autor zmiany aktualizuje powiązania w rozdziale 6, a druga osoba recenzuje PR w ciągu 48 godzin. Ustalenia zapisujemy w Issues i PR. Do scalenia potrzebna jest akceptacja drugiej osoby i zamknięcie dyskusji.

Proponujemy, aby w razie rozbieżności osoba odpowiedzialna za wynik zadania opisała warianty i uzasadniła wybór w Issue. Pytania o zakres lub zasady wypożyczenia kierujemy do zamawiającego. Do uzgodnienia w zespole pozostają kanał bieżącej komunikacji, stały termin spotkań i zasady zastępstw.
