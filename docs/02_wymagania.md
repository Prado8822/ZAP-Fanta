# 2. Specyfikacja Wymagań Systemowych

<!--
Właściciel wiodący: Analityk Biznesowy (FR, procesy) + QA / Tech Writer (NFR, testowalność). Termin: v0.5.
Minimum: ≥ 2 profile aktorów; ≥ 2 diagramy procesów (UML aktywności lub BPMN) ze ścieżkami błędów;
10–15 User Stories z MoSCoW, Given/When/Then dla każdego "Must"; 6–8 mierzalnych NFR z ≥ 4 charakterystyk ISO/IEC 25010.
Typowe błędy: wiele funkcji w jednej US ("…i…i…"); US z perspektywy systemu ("Jako system…");
NFR bez liczby i warunków pomiaru; diagram bez ścieżki błędu; inne nazwy aktorów w diagramie i w tabeli.
-->

## 2.1. Aktorzy systemu (role użytkowników i uprawnienia)

| ID | Aktor | Cel i odpowiedzialność | Uwierzytelnianie | Interesariusz |
|---|---|---|---|---|
| <a name="act-01"></a>ACT-01 | Gość | Chce znaleźć film i poznać cenę przed założeniem konta. Może zarejestrować konto klienta. | Bez logowania | [INT-02](01_karta_projektu.md#int-02) Widzowie |
| <a name="act-02"></a>ACT-02 | Klient | Chce obejrzeć wybrany film i wiedzieć, kiedy wygasa dostęp. Składa i opłaca zamówienie, a w historii sprawdza termin wygaśnięcia wypożyczenia. | Logowanie na konto klienta | [INT-02](01_karta_projektu.md#int-02) Widzowie |
| <a name="act-03"></a>ACT-03 | Redaktor katalogu | Chce udostępnić widzom ofertę z poprawną ceną. Sprawdza opis filmu i cenę wypożyczenia przed publikacją. | Logowanie na konto z uprawnieniami redaktora | [INT-03](01_karta_projektu.md#int-03) Redakcja katalogu |

Administrator infrastruktury ([INT-04](01_karta_projektu.md#int-04)) diagnozuje awarie na podstawie zapisów zdarzeń. W MVP nie ma odrębnej roli w aplikacji ani dostępu do zamówień przez interfejs użytkownika.

### Macierz uprawnień

<a name="uprawnienia"></a>**✔** oznacza operację dozwoloną, **✖** — zabronioną, a **własne** — dozwoloną wyłącznie w odniesieniu do zasobów zalogowanego użytkownika.

| Operacja | Gość (ACT-01) | Klient (ACT-02) | Redaktor katalogu (ACT-03) |
|---|:---:|:---:|:---:|
| Wyszukanie filmu i odczyt ceny opublikowanej oferty ([FR-01](#fr-01)) | ✔ | ✔ | ✔ |
| Rejestracja konta klienta | ✔ | ✖ | ✖ |
| Dostęp do konta po zalogowaniu ([FR-02](#fr-02) dla klienta) | ✖ | własne | własne |
| Wylogowanie z bieżącej sesji | ✖ | własne | własne |
| Złożenie zamówienia ([FR-03](#fr-03)) | ✖ | ✔ | ✖ |
| Odczyt listy zamówień, szczegółów i statusu zamówienia | ✖ | własne | ✖ |
| Zlecenie płatności za zamówienie ([FR-04](#fr-04)) | ✖ | własne | ✖ |
| Przekazanie wyniku płatności w imieniu operatora | ✖ | ✖ | ✖ |
| Odczyt historii wypożyczeń i terminu wygaśnięcia | ✖ | własne | ✖ |
| Żądanie odtworzenia filmu z wypożyczenia ([FR-05](#fr-05)) | ✖ | własne | ✖ |
| Zakończenie seansu | ✖ | własne | ✖ |
| Publikacja oferty filmu z opisem i ceną | ✖ | ✖ | ✔ |

**Logowanie.** Formularz logowania jest publiczny. Do chwili poprawnego uwierzytelnienia każdy ma uprawnienia gościa, także po błędnej próbie logowania. Rejestracja konta klienta nie nadaje uprawnień redaktora.

**Własność zasobu.** System przypisuje nowe zamówienie do konta zalogowanego klienta. Przy każdej operacji na zamówieniu, wypożyczeniu lub seansie sprawdza, czy zasób należy do tego konta. W przykładzie z [GWT-03](#gwt-03) klient widzi na liście tylko swoje zamówienie A. Nawet znając identyfikator cudzego zamówienia B, nie może odczytać jego szczegółów, zapłacić za nie ani uruchomić filmu na jego podstawie.

**Płatność i seans.** Wynik płatności przekazuje [operator płatności](01_karta_projektu.md#int-05). Odrzucona płatność nie daje prawa do filmu. Dla opłaconego wypożyczenia okres 72 godzin biegnie od pierwszej zgody na odtworzenie. Odmowa nie rozpoczyna odliczania, a kolejna zgoda nie przesuwa terminu.

**Do uzgodnienia.** Kto nadaje i odbiera uprawnienia redaktora? Kto zatwierdza cenę przed publikacją? Jak wycofanie oferty wpływa na opłacone wypożyczenia? Ilu użytkowników przewiduje zamawiający w każdej roli?

[Powiązania w matrycy](06_macierz_sledzenia.md#powiazania-aktorow) wskazują, które uprawnienia mają już scenariusze akceptacji.

## 2.2. Modele procesów biznesowych

<!--
Każdy proces: ID, nazwa, wyzwalacz, aktorzy, ścieżka główna (happy path) + ≥ 1 ścieżka błędu/alternatywna.
Tory (swimlanes) w Mermaid: subgraph na aktora. BPMN z innego narzędzia → źródło w docs/diagramy/, SVG w docs/img/.
Wzorce: S08 — atlas diagramów.
-->

W tabeli w rozdziale 2.3 podano nazwy procesów, które porządkują historie. Modele procesów powstaną w kolejnej wersji dokumentu.

## 2.3. Wymagania funkcjonalne (User Stories)

<!-- Priorytet MoSCoW: Must / Should / Could / Won't. Kryteria akceptacji Given/When/Then — obowiązkowo dla każdego Must. -->

### Zestawienie

| ID | Tytuł | User Story | Aktor | Priorytet | Proces | Moduł |
|---|---|---|---|---|---|---|
| [FR-01](#fr-01) | Wyszukanie filmu | Jako gość chcę wyszukać film po tytule, aby poznać cenę wypożyczenia przed założeniem konta. | Gość (ACT-01) | Must Have | Zamówienie i płatność | [MOD-02](01_karta_projektu.md#mod-02) |
| [FR-02](#fr-02) | Logowanie | Jako klient chcę zalogować się na swoje konto, aby uzyskać dostęp do własnych zamówień. | Klient (ACT-02) | Must Have | Zamówienie i płatność | [MOD-01](01_karta_projektu.md#mod-01) |
| [FR-03](#fr-03) | Złożenie zamówienia | Jako klient chcę zamówić wypożyczenie wybranego filmu, aby przed zapłatą sprawdzić tytuł i kwotę należności. | Klient (ACT-02) | Must Have | Zamówienie i płatność | [MOD-03](01_karta_projektu.md#mod-03) |
| [FR-04](#fr-04) | Płatność za zamówienie | Jako klient chcę opłacić swoje zamówienie, aby uzyskać prawo do uruchomienia filmu. | Klient (ACT-02) | Must Have | Zamówienie i płatność | [MOD-04](01_karta_projektu.md#mod-04) |
| [FR-05](#fr-05) | Pierwsze odtworzenie filmu | Jako klient chcę uruchomić opłacony film, aby wykorzystać pełne 72 godziny na oglądanie od pierwszej zgody na odtworzenie. | Klient (ACT-02) | Must Have | Uruchomienie i zakończenie seansu | [MOD-05](01_karta_projektu.md#mod-05) |

### Kryteria akceptacji

Kwoty, tytuły filmów i oznaczenia zamówień to dane przykładowe. Każdy scenariusz opisuje osobny przypadek.

#### FR-01: Wyszukanie filmu

<a name="fr-01"></a>[MOD-02](01_karta_projektu.md#mod-02) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-01)

<a name="gwt-01"></a>**GWT-01 — Film w ofercie**

- **Given** W katalogu są tylko dwa filmy z opublikowaną ofertą — „Północny brzeg” za 12 zł i „Latarnia” za 9 zł.
- **When** Gość wyszukuje „Północny brzeg”.
- **Then** System wyświetla jeden wynik, „Północny brzeg”, z ceną wypożyczenia 12 zł.

<a name="gwt-02"></a>**GWT-02 — Brak wyników**

- **Given** Gość widzi wynik poprzedniego wyszukiwania. W katalogu nie ma filmu „Letni deszcz”.
- **When** Gość wyszukuje „Letni deszcz”.
- **Then** System pokazuje pustą listę i informację o braku wyników. Poprzedni wynik znika.

#### FR-02: Logowanie

<a name="fr-02"></a>[MOD-01](01_karta_projektu.md#mod-01) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-02)

<a name="gwt-03"></a>**GWT-03 — Poprawne dane**

- **Given** Klient jest wylogowany. Na jego koncie widnieje tylko zamówienie A, a zamówienie B należy do innego klienta.
- **When** Klient podaje poprawne dane logowania.
- **Then** System loguje klienta. Na liście jego zamówień widnieje wyłącznie A.

<a name="gwt-04"></a>**GWT-04 — Błędne dane**

- **Given** Klient ma konto i jest wylogowany.
- **When** Klient podaje nieprawidłowe dane logowania.
- **Then** System informuje o nieudanym logowaniu. Klient pozostaje wylogowany i nie ma dostępu do listy zamówień.

#### FR-03: Złożenie zamówienia

<a name="fr-03"></a>[MOD-03](01_karta_projektu.md#mod-03) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-03)

<a name="gwt-05"></a>**GWT-05 — Dostępna oferta**

- **Given** Zalogowany klient wybrał „Północny brzeg”. Oferta pozostaje dostępna w cenie 12 zł.
- **When** Klient potwierdza zamówienie.
- **Then** System tworzy na koncie klienta jedno nieopłacone zamówienie. W podsumowaniu widnieją „Północny brzeg” i kwota 12 zł do zapłaty.

<a name="gwt-06"></a>**GWT-06 — Próba zamówienia bez logowania**

- **Given** Gość wybrał dostępną ofertę filmu i nie jest zalogowany.
- **When** Gość próbuje złożyć zamówienie.
- **Then** System prosi o zalogowanie. Nie powstaje zamówienie ani zobowiązanie do zapłaty.

#### FR-04: Płatność za zamówienie

<a name="fr-04"></a>[MOD-04](01_karta_projektu.md#mod-04) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-04)

<a name="gwt-07"></a>**GWT-07 — Operator potwierdza zapłatę**

- **Given** Klient zlecił płatność za własne nieopłacone zamówienie A. Nie ma jeszcze prawa do uruchomienia filmu z tego zamówienia.
- **When** Operator potwierdza zapłatę za zamówienie A.
- **Then** System oznacza A jako opłacone i przyznaje klientowi prawo do uruchomienia filmu. Początek i koniec okresu 72 godzin pozostają nieustalone.

<a name="gwt-08"></a>**GWT-08 — Operator odrzuca płatność**

- **Given** Klient płaci za nieopłacone zamówienie B. Nie ma innego wypożyczenia tego filmu.
- **When** Operator odrzuca płatność za B.
- **Then** System pokazuje odrzucenie płatności. Zamówienie B pozostaje nieopłacone, klient nie uzyskuje prawa do uruchomienia filmu i odliczanie nie rozpoczyna się.

#### FR-05: Pierwsze odtworzenie filmu

<a name="fr-05"></a>[MOD-05](01_karta_projektu.md#mod-05) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-05)

<a name="gwt-09"></a>**GWT-09 — Pierwsza zgoda na odtworzenie**

- **Given** Zalogowany klient ma prawo do uruchomienia filmu z opłaconego zamówienia A. Nie otrzymał jeszcze zgody na odtworzenie. Termin wygaśnięcia nie jest ustalony. Wszystkie warunki dostępu są spełnione.
- **When** Klient wybiera „Odtwórz”.
- **Then** System zezwala na odtworzenie i zapisuje chwilę wydania tej pierwszej zgody jako początek okresu 72 godzin. Jeśli wydaje zgodę we wtorek o 20.00 UTC, pokazuje klientowi termin wygaśnięcia w piątek o 20.00 UTC.

<a name="gwt-10"></a>**GWT-10 — Próba odtworzenia po odrzuceniu płatności**

- **Given** Operator odrzucił płatność za zamówienie B. Zalogowany klient nie ma innego prawa do tego filmu.
- **When** Klient żąda odtworzenia filmu z zamówienia B.
- **Then** System odmawia odtworzenia i informuje o braku potwierdzonej zapłaty. Nie zapisuje początku ani końca okresu 72 godzin.

**Granica 72 godzin.** Kolejna zgoda na odtworzenie tego samego wypożyczenia nie zmienia terminu wygaśnięcia. W przykładzie z GWT-09 system odmawia dostępu już w piątek o 20.00 UTC. [Przykład w matrycy](06_macierz_sledzenia.md#granica-czasu) pokazuje też odmowę przed pierwszą zgodą i wznowienie seansu.

**Do uzgodnienia z zamawiającym.** [Karta projektu](01_karta_projektu.md) pozostawia otwarte pytania o zmianę ceny, sposób potwierdzenia kwoty i obsługę opóźnionych lub powtórzonych potwierdzeń płatności. Trzeba też ustalić, ile czasu klient ma na pierwszy seans i co zrobić, gdy po udzieleniu zgody dostawca nie uruchomi filmu.

## 2.4. Wymagania niefunkcjonalne (ISO/IEC 25010)

<!--
Charakterystyki ISO/IEC 25010: przydatność funkcjonalna, wydajność, kompatybilność, użyteczność (interaction capability),
niezawodność, bezpieczeństwo, utrzymywalność, przenaszalność (flexibility), [w wersji 2023 także: safety].
Każde NFR: wartość + jednostka + warunki + sposób weryfikacji. ZŁE: "System ma być szybki".
-->

Wersja v0.1 obejmuje wymagania funkcjonalne. Wymagania niefunkcjonalne i sposób ich pomiaru pozostają do opracowania.
