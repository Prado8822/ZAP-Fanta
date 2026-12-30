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

Nazwy ról i stanów stosujemy zgodnie ze [słownikiem](01_karta_projektu.md#slownik). Gość po założeniu konta może zalogować się jako klient. Konto z uprawnieniami redaktora katalogu umożliwia publikację. [NFR-06](#nfr-06) opisuje proponowany drugi składnik logowania dla tej roli.

Administrator infrastruktury ([INT-04](01_karta_projektu.md#int-04)) diagnozuje awarie na podstawie zapisów zdarzeń. W MVP nie ma odrębnej roli w aplikacji ani dostępu do zamówień przez interfejs użytkownika.

### Macierz uprawnień

<a name="uprawnienia"></a>**✔** oznacza operację dozwoloną, **✖** — zabronioną, a **własne** — dozwoloną wyłącznie w odniesieniu do zasobów zalogowanego użytkownika.

| Operacja | Gość (ACT-01) | Klient (ACT-02) | Redaktor katalogu (ACT-03) |
|---|:---:|:---:|:---:|
| Wyszukanie filmu i odczyt ceny opublikowanej oferty ([FR-01](#fr-01)) | ✔ | ✔ | ✔ |
| Rejestracja konta klienta ([FR-06](#fr-06)) | ✔ | ✖ | ✖ |
| Dostęp do konta po zalogowaniu ([FR-02](#fr-02), [GWT-20](#gwt-20)) | ✖ | własne | własne |
| Wylogowanie z bieżącej sesji | ✖ | własne | własne |
| Złożenie zamówienia ([FR-03](#fr-03)) | ✖ | ✔ | ✖ |
| Odczyt listy zamówień, szczegółów i stanu zamówienia ([FR-09](#fr-09)) | ✖ | własne | ✖ |
| Zlecenie płatności za zamówienie ([FR-04](#fr-04)) | ✖ | własne | ✖ |
| Przekazanie wyniku płatności w imieniu operatora | ✖ | ✖ | ✖ |
| Odczyt historii wypożyczeń i terminu wygaśnięcia ([FR-09](#fr-09)) | ✖ | własne | ✖ |
| Żądanie odtworzenia filmu z wypożyczenia ([FR-05](#fr-05), [FR-08](#fr-08)) | ✖ | własne | ✖ |
| Zakończenie własnego seansu przed terminem | ✖ | własne | ✖ |
| Publikacja oferty filmu z opisem i ceną ([FR-07](#fr-07)) | ✖ | ✖ | ✔ |

Wygaśnięcie dostępu według [FR-08](#fr-08) następuje automatycznie. Klient może wcześniej zakończyć własny seans. W obu przypadkach obowiązuje [RB-04](#rb-04).

**Logowanie.** Formularz logowania jest publiczny. Do chwili poprawnego uwierzytelnienia każdy ma uprawnienia gościa, także po błędnej próbie logowania. Rejestracja konta klienta nie nadaje uprawnień redaktora.

**Własność zasobu.** System przypisuje nowe zamówienie do konta zalogowanego klienta. Przy każdej operacji na zamówieniu, wypożyczeniu lub seansie sprawdza, czy zasób należy do tego konta. W przykładzie z [GWT-03](#gwt-03) klient widzi na liście tylko swoje zamówienie A. Nawet znając identyfikator cudzego zamówienia B, nie może odczytać jego szczegółów, zapłacić za nie ani uruchomić filmu na jego podstawie.

**Płatność i seans.** Wynik płatności przekazuje [operator płatności](01_karta_projektu.md#int-05). Odrzucona płatność nie daje prawa do filmu. Dla opłaconego wypożyczenia okres 72 godzin biegnie od pierwszej zgody na odtworzenie. Odmowa nie rozpoczyna odliczania, a kolejna zgoda nie przesuwa terminu.

**Do uzgodnienia.** Kto nadaje i odbiera uprawnienia redaktora? Kto zatwierdza cenę przed publikacją? Jak wycofanie oferty wpływa na opłacone wypożyczenia? Ilu użytkowników przewiduje zamawiający w każdej roli?

[Powiązania w matrycy](06_macierz_sledzenia.md#powiazania-aktorow) wskazują, które uprawnienia mają już scenariusze akceptacji.

## 2.2. Modele procesów biznesowych

### PROC-01. Zamówienie i płatność

<a name="proc-01"></a>**Wyzwalacz** — widz wybiera film z opublikowanej oferty i chce go wypożyczyć.

**Uczestnicy** — [Gość](#act-01), [Klient](#act-02), system wypożyczalni i [operator płatności](01_karta_projektu.md#int-05).

```mermaid
flowchart TD
    Film(["Gość lub klient wyszukuje<br/>film i wybiera ofertę"])
    Film -- "Gość" --> Login["Gość w razie potrzeby<br/>zakłada konto, a następnie<br/>podaje dane logowania"]
    Film -- "Zalogowany klient" --> Auth
    Login --> Auth{"System sprawdza<br/>sesję klienta"}
    Auth -- "Brak sesji" --> NoOrder(["Brak zamówienia<br/>i zobowiązania do zapłaty"])
    Auth -- "Aktywna sesja" --> Offer{"Klient sprawdza<br/>aktualną cenę"}
    Offer -- "Rezygnuje po zmianie ceny" --> NoOrder
    Offer -- "Potwierdza zamówienie" --> Order["System tworzy nieopłacone<br/>zamówienie klienta<br/>i pokazuje tytuł oraz kwotę"]
    Order --> Pay["Klient zleca płatność<br/>za własne zamówienie"]
    Pay --> Send["System sprawdza własność<br/>i przekazuje zlecenie"]
    Send --> Process["Operator płatności<br/>przetwarza zlecenie"]
    Process --> Result{"Co system pokazuje<br/>w historii klienta?"}
    Result -- "Operator odrzucił płatność" --> Rejected(["Zamówienie nieopłacone<br/>Płatność odrzucona<br/>Brak prawa do filmu"])
    Result -- "Operator potwierdził zapłatę" --> Paid(["Zamówienie opłacone<br/>System przyznaje prawo<br/>do uruchomienia filmu<br/>72 godziny jeszcze<br/>nie biegną"])
    Result -- "Brak odpowiedzi operatora" --> Unknown(["Zamówienie bez<br/>potwierdzenia zapłaty<br/>Wynik nieznany<br/>Brak prawa do filmu"])
```

Gość wybiera ofertę ([FR-01](#fr-01)), w razie potrzeby zakłada konto ([FR-06](#fr-06)) i loguje się ([FR-02](#fr-02)). Zalogowany klient składa zamówienie ([FR-03](#fr-03)), zleca płatność ([FR-04](#fr-04)) i może sprawdzić wynik w swojej historii ([FR-09](#fr-09)). Tylko potwierdzenie zapłaty przez operatora daje prawo do filmu ([RB-02](#rb-02)), a 72 godziny biegną dopiero od pierwszej zgody na odtworzenie danego wypożyczenia ([RB-03](#rb-03)).

**Wybór oferty.** Filtrowanie według gatunku ([FR-11](#fr-11)) i sortowanie według tytułu ([FR-13](#fr-13)) są opcjonalne. Gość może znaleźć ofertę po tytule bez obu tych funkcji. Aby złożyć zamówienie, musi się zalogować jako klient.

**Brak odpowiedzi.** Powrót z bramki płatniczej nie potwierdza zapłaty. Po odrzuceniu płatności zamówienie pozostaje nieopłacone, a gdy operator nie odpowiada, wynik płatności jest nieznany. W obu przypadkach klient nie uzyskuje prawa do filmu z tego zamówienia.

**Do uzgodnienia z operatorem i zamawiającym** ([ZAL-02](01_karta_projektu.md#zal-02)) — jak długo czekać na odpowiedź, jak sprawdzić wynik, kiedy dopuścić ponowienie płatności i jak obsłużyć spóźnione potwierdzenie po anulowaniu zamówienia?

**Zmiana ceny.** Rezygnacja po zmianie ceny to przykładowa decyzja klienta. Sposób akceptacji nowej ceny przed złożeniem zamówienia i propozycja zachowania kwoty już złożonego zamówienia pozostają do uzgodnienia ([RB-01](#rb-01), [GWT-21](#gwt-21)).

[Powiązania PROC-01 w matrycy](06_macierz_sledzenia.md#powiazania-proc-01)

### PROC-02. Uruchomienie i zakończenie seansu

<a name="proc-02"></a>**Wyzwalacz** — zalogowany [klient](#act-02) wybiera „Odtwórz” w historii wypożyczeń. System sprawdza, czy wypożyczenie należy do klienta i czy operator potwierdził zapłatę w [PROC-01](#proc-01).

W historii wypożyczeń ([FR-09](#fr-09)) klient widzi stan zamówienia z [PROC-01](#proc-01). Dla opłaconego zamówienia przed pierwszą zgodą system informuje, że 72 godziny jeszcze nie biegną. Po pierwszej zgodzie pokazuje termin wygaśnięcia i pozostały czas ([GWT-17](#gwt-17)).

**Miejsce na seans** oznacza możliwość rozpoczęcia jednego seansu w ramach proponowanego limitu dla konta ([RB-05](#rb-05)). Liczba miejsc i wybór między liczeniem seansów a liczeniem urządzeń wymagają uzgodnienia.

```mermaid
flowchart TD
    Start(["Klient wybiera „Odtwórz”"])
    Start --> Access{"System sprawdza<br/>prawo do filmu<br/>i termin dostępu"}
    Access -- "Brak prawa" --> Deny(["System odmawia.<br/>Nie powstaje seans<br/>ani nowy termin"])
    Access -- "Dostęp wygasł" --> Deny
    Access -- "Prawo ważne" --> Slot{"System sprawdza<br/>limit seansów"}
    Slot -- "Brak miejsca" --> Deny
    Slot -- "Wolne miejsce" --> Mode{"Czy system wydał już<br/>zgodę w ramach tego<br/>wypożyczenia?"}
    Mode -- "Nie" --> First["System udziela pierwszej<br/>zgody i zajmuje miejsce.<br/>Od tej chwili biegną<br/>72 godziny"]
    Mode -- "Tak" --> Resume["System zajmuje miejsce<br/>i zezwala na wznowienie<br/>tylko do ustalonego<br/>terminu"]
    First --> Play["Klient ogląda film.<br/>W historii widzi termin<br/>wygaśnięcia dostępu"]
    Resume --> Play
    Play --> Event{"Co kończy lub<br/>przerywa seans?"}
    Event -- "Klient kończy seans" --> Stop(["System zwalnia miejsce.<br/>Termin pozostaje bez zmian"])
    Event -- "Mija termin dostępu" --> Expire(["System kończy dostęp<br/>i zwalnia miejsce"])
    Event -- "Połączenie zerwane" --> Lost(["Seans przerwany.<br/>Kiedy zwolnić miejsce?<br/>Do uzgodnienia"])
```

Przy odmowie system nie zajmuje miejsca, a jeśli klient nie uzyskał jeszcze pierwszej zgody, 72 godziny nie zaczynają biec ([FR-05](#fr-05), [RB-03](#rb-03)). Klient może wznowić seans tylko przed terminem widocznym w historii ([FR-09](#fr-09)), a w chwili wygaśnięcia system odmawia wznowienia i kończy dostęp także podczas oglądania ([FR-08](#fr-08), [RB-04](#rb-04)). Wznowienie, zakończenie seansu i utrata połączenia nie przesuwają terminu wypożyczenia.

**Utrata połączenia.** Po czym system rozpozna koniec seansu i kiedy zwolni miejsce? Jak odróżni powrót do tego samego seansu od próby zajęcia kolejnego miejsca? Z dostawcą trzeba też potwierdzić możliwość przerwania transmisji dokładnie w chwili wygaśnięcia dostępu ([ZAL-03](01_karta_projektu.md#zal-03)).

[Powiązania PROC-02 w matrycy](06_macierz_sledzenia.md#powiazania-proc-02)

### PROC-03. Publikacja oferty

<a name="proc-03"></a>**Wyzwalacz** — [redaktor katalogu](#act-03) chce udostępnić ofertę wypożyczenia jednego filmu. Loguje się na konto redaktora zgodnie z [FR-02](#fr-02) i [GWT-20](#gwt-20).

```mermaid
flowchart TD
    Start(["Redaktor loguje się<br/>i otwiera formularz oferty"])
    Start --> Film{"Redaktor wybiera film"}
    Film -- "Film w katalogu" --> Existing["Redaktor wskazuje<br/>istniejący film"]
    Film -- "Nowy film" --> New["Redaktor wprowadza<br/>dane nowego filmu"]
    Existing --> Submit["Redaktor podaje opis i cenę<br/>oraz wybiera „Opublikuj”"]
    New --> Submit
    Submit --> Role{"System sprawdza sesję<br/>i uprawnienie do publikacji"}
    Role -- "Brak sesji lub uprawnienia" --> Deny(["System odmawia.<br/>Brak publikacji"])
    Role -- "Uprawnienie potwierdzone" --> Valid{"System sprawdza<br/>opis i cenę"}
    Valid -- "Błędna cena lub opis" --> Invalid(["System wskazuje brak<br/>lub błąd danych.<br/>Brak publikacji"])
    Valid -- "Dane poprawne" --> Conflict{"System sprawdza,<br/>czy zapis koliduje<br/>z danymi katalogu"}
    Conflict -- "Konflikt lub duplikat" --> Reject(["System odrzuca zapis.<br/>Publiczna oferta<br/>pozostaje bez zmian"])
    Conflict -- "Brak konfliktu" --> Publish(["System publikuje ofertę<br/>z opisem i ceną.<br/>Oferta widoczna w katalogu"])
```

[FR-07](#fr-07) pozwala opublikować ofertę zarówno dla filmu już ujętego w katalogu, jak i dla nowego filmu. Przy próbie publikacji system ponownie sprawdza uprawnienie redaktora i odrzuca zgłoszenie przy braku uprawnienia, błędzie danych lub konflikcie. Po błędzie redaktor może poprawić dane i ponowić próbę, a przy konflikcie sprawdza stan katalogu, który system zachowuje bez zmian.

**Funkcje opcjonalne.** Przed publikacją redaktor może wyświetlić podgląd danych ([FR-15](#fr-15), Could Have). Gdy oferta jest opublikowana, może poprawić jej opis ([FR-12](#fr-12), Should Have) lub wycofać ją z nowych zamówień ([FR-10](#fr-10), Should Have). Może też sprawdzić własne wpisy o udanych publikacjach ([FR-14](#fr-14), Could Have). Podgląd nie zmienia katalogu, a korekta opisu nie zmienia ceny. Wyłączenie każdej z tych funkcji pozostawia główną ścieżkę FR-07 dostępną.

**Do uzgodnienia z zamawiającym.**

- Co identyfikuje film i równoważną ofertę? Konflikt może wystąpić, gdy w trakcie pracy redaktora opublikowano już tę samą ofertę. Sam zbieżny tytuł nie rozstrzyga, czy chodzi o ten sam film.
- Kto zatwierdza cenę, jakie kwoty i waluty są dopuszczalne i jak rozliczyć wcześniej złożone zamówienia po zmianie ceny? Zachowanie ceny z chwili zamówienia to propozycja [RB-01](#rb-01), do sprawdzenia według [GWT-21](#gwt-21).
- Czy i jak redaktor wskazuje planowany koniec dostępności oferty? Skutki wycofania dla opłaconych wypożyczeń wymagają decyzji zgodnie z [RB-06](#rb-06). Termin dostępności oferty dotyczy składania zamówień. Okno 72 godzin danego wypożyczenia jest liczone według [RB-03](#rb-03).

[Powiązania PROC-03 w matrycy](06_macierz_sledzenia.md#powiazania-proc-03)

## 2.3. Wymagania funkcjonalne (User Stories)

<!-- Priorytet MoSCoW: Must / Should / Could / Won't. Kryteria akceptacji Given/When/Then — obowiązkowo dla każdego Must. -->

[Zestawienie 15 historii](#zestawienie) zamyka tę sekcję. Dziewięć historii Must Have ma po dwa podstawowe scenariusze i po co najmniej jednym [dodatkowym przypadku granicznym](#przypadki-graniczne).

### Reguły biznesowe i źródła decyzji

Zakres MVP i sposób liczenia 72 godzin wynikają z [karty projektu, rozdz. 1.3](01_karta_projektu.md#mod-05). Role i dostęp do własnych zasobów określa [macierz uprawnień](#uprawnienia). [Matryca śledzenia](06_macierz_sledzenia.md#zrodla-fr) wskazuje źródło potrzeby i reguły dla każdej historii. Propozycje zespołu wymagają uzgodnienia z zamawiającym.

| Reguła | Zakres MVP lub otwarta kwestia | Propozycja lub sposób weryfikacji | Źródło w karcie projektu |
|---|---|---|---|
| <a name="rb-01"></a>RB-01 Cena zamówienia | Cena widoczna przy składaniu zamówienia pochodzi z opublikowanej oferty. | **Propozycja zespołu.** Kwotę i walutę zapisujemy w chwili złożenia zamówienia. Późniejsze zmiany oferty nie zmieniają tej należności. | [MOD-02](01_karta_projektu.md#mod-02), [MOD-03](01_karta_projektu.md#mod-03), [MOD-06](01_karta_projektu.md#mod-06) |
| <a name="rb-02"></a>RB-02 Potwierdzenie zapłaty | Prawo do filmu powstaje po potwierdzeniu zapłaty przez operatora. Odrzucenie płatności nie daje prawa. | **Propozycja zespołu.** Każdą transakcję rozpoznajemy po unikalnym identyfikatorze. Sprawdzamy zgodność zamówienia, kwoty i waluty. Przy rozbieżności wstrzymujemy przyznanie prawa do wyjaśnienia sprawy. Na jedno zamówienie przypada najwyżej jedno prawo, także po powtórzeniu potwierdzenia. Gdy wynik jest nieznany, sprawdzamy go przed ponownym obciążeniem. | [MOD-04](01_karta_projektu.md#mod-04), [INT-05](01_karta_projektu.md#int-05), [ZAL-02](01_karta_projektu.md#zal-02) |
| <a name="rb-03"></a>RB-03 Pierwsza zgoda | Pierwsza zgoda na odtworzenie w ramach danego wypożyczenia rozpoczyna okres 72 godzin. Zapłata i odmowa dostępu nie rozpoczynają odliczania. | **Propozycja zespołu.** Początek i koniec zapisujemy razem w UTC, tylko raz dla danego wypożyczenia, także przy równoczesnych żądaniach. | [MOD-05](01_karta_projektu.md#mod-05), [ZAL-01](01_karta_projektu.md#zal-01) |
| <a name="rb-04"></a>RB-04 Koniec dostępu | Od pierwszej zgody można wznawiać seans wyłącznie przed upływem 72 godzin. Zatrzymanie i ponowne uruchomienie nie zmieniają terminu. W chwili wygaśnięcia ustaje również dostęp do trwającego seansu. | **Do sprawdzenia z dostawcą.** Jak przerwać transmisję dokładnie w chwili wygaśnięcia? Żadna zgoda na rozpoczęcie ani kontynuację seansu nie może sięgać poza ten termin. | [MOD-05](01_karta_projektu.md#mod-05), [INT-06](01_karta_projektu.md#int-06), [ZAL-03](01_karta_projektu.md#zal-03) |
| <a name="rb-05"></a>RB-05 Równoczesne seanse | Zamawiający ma rozstrzygnąć, czy liczyć urządzenia, czy seanse. | **Propozycja zespołu.** Najwyżej dwa aktywne seanse na konto. Przy jednym wolnym miejscu tylko jedno z dwóch równoczesnych żądań może je zająć. Ponowienie tego samego żądania nie zajmuje kolejnego miejsca. Zakończenie lub wygaśnięcie seansu zwalnia miejsce. | [MOD-05](01_karta_projektu.md#mod-05) |
| <a name="rb-06"></a>RB-06 Koniec oferty | Zamawiający ma określić skutki wycofania oferty dla już opłaconych zamówień. | **Propozycja zespołu.** Po wycofaniu oferty nie można jej zamówić. Zachowujemy historię i opłacone prawa do filmu na dotychczasowych warunkach. | [MOD-02](01_karta_projektu.md#mod-02), [MOD-03](01_karta_projektu.md#mod-03), [MOD-05](01_karta_projektu.md#mod-05), [MOD-06](01_karta_projektu.md#mod-06) |

**Otwarte pytania.** [Karta projektu](01_karta_projektu.md#pytania) zbiera pytania do zamawiającego. Przy [PROC-01](#proc-01) opisano brak odpowiedzi operatora i zmianę ceny, przy [PROC-02](#proc-02) zerwanie połączenia, a przy [PROC-03](#proc-03) rozpoznawanie duplikatów i wycofanie oferty.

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
- **Then** System zezwala na odtworzenie i zapisuje chwilę wydania tej pierwszej zgody jako początek okresu 72 godzin. Jeśli wydaje zgodę we wtorek o 20:00 UTC, pokazuje klientowi termin wygaśnięcia w piątek o 20:00 UTC.

<a name="gwt-10"></a>**GWT-10 — Próba odtworzenia po odrzuceniu płatności**

- **Given** Operator odrzucił płatność za zamówienie B. Zalogowany klient nie ma innego prawa do tego filmu.
- **When** Klient żąda odtworzenia filmu z zamówienia B.
- **Then** System odmawia odtworzenia i informuje o braku potwierdzonej zapłaty. Nie zapisuje początku ani końca okresu 72 godzin.

#### FR-06: Rejestracja konta klienta

<a name="fr-06"></a>[MOD-01](01_karta_projektu.md#mod-01) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-06)

Na potrzeby scenariuszy zespół przyjął, że identyfikator logowania musi być unikalny. Wybór identyfikatora i zakres danych rejestracyjnych wymagają uzgodnienia.

<a name="gwt-11"></a>**GWT-11 — Nowe konto**

- **Given** Gość podał komplet wymaganych danych. Identyfikator logowania „widz17” jest wolny.
- **When** Gość zatwierdza rejestrację.
- **Then** System potwierdza utworzenie jednego konta „widz17” z rolą klienta. Konto pozwala się zalogować i nie daje uprawnień redaktora.

<a name="gwt-12"></a>**GWT-12 — Zajęty identyfikator**

- **Given** Istnieje jedno konto „widz17” z zamówieniem A.
- **When** Gość wysyła formularz rejestracji z tym samym identyfikatorem.
- **Then** System odmawia rejestracji. Nadal istnieje jedno konto „widz17”, a gość nie uzyskuje dostępu do A.

#### FR-07: Publikacja oferty filmu

<a name="fr-07"></a>[MOD-06](01_karta_projektu.md#mod-06) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-07)

<a name="gwt-13"></a>**GWT-13 — Oferta dostępna w katalogu**

- **Given** Zalogowany redaktor katalogu przygotował opis filmu „Latarnia” i cenę wypożyczenia 9 zł. W katalogu nie ma jeszcze oferty tego filmu.
- **When** Redaktor publikuje ofertę.
- **Then** W katalogu pojawia się jedna oferta filmu „Latarnia” z podanym opisem i ceną 9 zł. Klient może ją wybrać do zamówienia.

<a name="gwt-14"></a>**GWT-14 — Próba publikacji przez klienta**

- **Given** Zalogowany klient bez uprawnień redaktora zna tytuł, opis i cenę filmu „Latarnia”. W katalogu nie ma tego filmu.
- **When** Klient wysyła żądanie publikacji oferty.
- **Then** System odmawia publikacji z powodu braku uprawnień. W katalogu nadal nie ma oferty filmu „Latarnia”.

#### FR-08: Wygaśnięcie dostępu do filmu

<a name="fr-08"></a>[MOD-05](01_karta_projektu.md#mod-05) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-08)

<a name="gwt-15"></a>**GWT-15 — Sekunda przed wygaśnięciem**

- **Given** Zalogowany klient otrzymał pierwszą zgodę na odtworzenie we wtorek o 20:00:00 UTC. Zakończył poprzedni seans i spełnia pozostałe warunki dostępu.
- **When** W piątek o 19:59:59 UTC klient ponownie uruchamia film z tego wypożyczenia.
- **Then** System udziela zgody tylko na pozostałą sekundę. Historia nadal wskazuje, że dostęp wygasa w piątek o 20:00:00 UTC.

<a name="gwt-16"></a>**GWT-16 — Dokładnie po 72 godzinach**

- **Given** Pierwszą zgodę na odtworzenie klient otrzymał we wtorek o 20:00:00 UTC. Jest zalogowany i nie ma innego wypożyczenia tego filmu.
- **When** W piątek o 20:00:00 UTC klient próbuje wznowić seans.
- **Then** System odmawia dostępu i informuje o wygaśnięciu wypożyczenia. Nie powstaje nowy seans. Termin wygaśnięcia pozostaje bez zmian.

#### FR-09: Historia wypożyczeń i stan zamówienia

<a name="fr-09"></a>[MOD-03](01_karta_projektu.md#mod-03) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-09)

<a name="gwt-17"></a>**GWT-17 — Własne zamówienia na różnych etapach**

- **Given** Zalogowany klient ma trzy zamówienia. Wypożyczenie z A wygasa w piątek o 20:00 UTC. Operator odrzucił płatność za C. Klient opłacił D i jeszcze nie uzyskał pierwszej zgody. Zamówienie B należy do innego klienta.
- **When** W piątek o 18:00 UTC klient otwiera historię na swoim koncie.
- **Then** Widoczne są wyłącznie A, C i D. Przy A klient widzi potwierdzenie zapłaty, termin 20:00 UTC i 2 godziny do końca. Przy C widzi odrzucenie płatności i brak prawa do filmu, bez terminu wygaśnięcia. Przy D widzi potwierdzenie zapłaty i informację, że 72 godziny jeszcze nie biegną.

<a name="gwt-18"></a>**GWT-18 — Cudze zamówienie**

- **Given** Zalogowany klient zna identyfikator zamówienia B należącego do innego klienta.
- **When** Klient podaje identyfikator B, aby odczytać szczegóły tego zamówienia.
- **Then** System odmawia dostępu. Odpowiedź nie zawiera tytułu, kwoty, stanu płatności, terminu dostępu ani danych właściciela B.

### Dodatkowe przypadki graniczne

<a name="przypadki-graniczne"></a>Scenariusze oznaczone jako propozycje pokazują skutki rozważanych reguł. [Przykład w matrycy](06_macierz_sledzenia.md#granica-czasu) łączy zapłatę, pierwszą zgodę, wznowienie i wygaśnięcie w jednym przebiegu.

| Scenariusz i wymaganie | Given | When | Then |
|---|---|---|---|
| <a name="gwt-19"></a>GWT-19 · [FR-01](#fr-01) | Jedyną ofertę filmu „Latarnia” przygotowano do publikacji, ale jeszcze jej nie opublikowano. | Gość wpisuje w wyszukiwarce tytuł „Latarnia”. | Lista jest pusta. Gość nie widzi roboczej ceny. |
| <a name="gwt-20"></a>GWT-20 · [FR-02](#fr-02) | Wylogowany redaktor ma konto z uprawnieniami do publikacji. | Redaktor podaje poprawne dane logowania. | Uzyskuje dostęp do publikacji. Nie uzyskuje dostępu do historii klientów. |
| <a name="gwt-21"></a>GWT-21 · [FR-03](#fr-03) | Klient złożył zamówienie A za 12 zł. Cena w katalogu wzrosła do 15 zł. | Klient otwiera podsumowanie A. | **Propozycja RB-01.** Kwota do zapłaty za A nadal wynosi 12 zł. |
| <a name="gwt-22"></a>GWT-22 · [FR-04](#fr-04) | Operator potwierdził transakcję P dla A. Klient ma z tego zamówienia jedno prawo do filmu. | Operator ponownie przesyła potwierdzenie P. | **Propozycja RB-02.** A nadal daje jedno prawo. Powiadomienie nie uruchamia odliczania. |
| <a name="gwt-23"></a>GWT-23 · [FR-05](#fr-05) | Klient ma opłacone wypożyczenie bez daty aktywacji i jeden trwający seans innego filmu. | Klient równocześnie wysyła dwa różne żądania pierwszego odtworzenia z tego wypożyczenia. | **Propozycja RB-05.** Jedna zgoda i jedna odmowa. Łącznie trwają dwa seanse. Pierwsza zgoda wyznacza jeden termin wygaśnięcia zgodnie z RB-03. |
| <a name="gwt-24"></a>GWT-24 · [FR-06](#fr-06) | Gość ma komplet danych do rejestracji. | Gość próbuje zarejestrować się z rolą redaktora. | System odmawia nadania roli redaktora. Gość nie może publikować ofert. |
| <a name="gwt-25"></a>GWT-25 · [FR-07](#fr-07) | Zalogowany redaktor przygotował opis filmu bez ceny. | Redaktor próbuje opublikować ofertę. | System wskazuje brak ceny. Oferta nie pojawia się w katalogu. |
| <a name="gwt-26"></a>GWT-26 · [FR-08](#fr-08) | Trwa seans z wypożyczenia aktywowanego we wtorek o 20:00:00 UTC. | Nadchodzi piątek, 20:00:00 UTC. | Dostęp wygasa. System nie przedłuża seansu, a odtwarzanie ustaje. Możliwość przerwania transmisji wymaga potwierdzenia u dostawcy. |
| <a name="gwt-27"></a>GWT-27 · [FR-09](#fr-09) | Gość zna identyfikator zamówienia A. | Gość żąda szczegółów A. | System wymaga logowania i nie zwraca danych zamówienia. |
| <a name="gwt-28"></a>GWT-28 · [FR-09](#fr-09) | Zalogowany redaktor zna identyfikator konta klienta. | Redaktor żąda historii wypożyczeń tego klienta. | System odmawia dostępu i nie zwraca żadnego wpisu. |
| <a name="gwt-29"></a>GWT-29 · [FR-09](#fr-09) | Oferta została wycofana. Opłacone wypożyczenie klienta ma wygasnąć w piątek o 20:00 UTC. | Klient otwiera historię w czwartek. | **Propozycja RB-06.** Wpis nadal jest widoczny, a dostęp pozostaje aktywny do godziny 20:00 UTC w piątek. |
| <a name="gwt-30"></a>GWT-30 · [FR-05](#fr-05) | Klient ma już dwa aktywne seanse i trzecie opłacone wypożyczenie bez daty aktywacji. | Klient próbuje po raz pierwszy odtworzyć trzeci film. | **Propozycja RB-05.** System odmawia z powodu limitu. Nadal trwają dwa seanse. Dla trzeciego wypożyczenia odliczanie nie rozpoczyna się. |
| <a name="gwt-31"></a>GWT-31 · [FR-04](#fr-04) | Zalogowany klient zna identyfikator cudzego nieopłaconego zamówienia B. | Klient zleca płatność za B. | System odmawia. Do operatora nie trafia żadne zlecenie, a B pozostaje nieopłacone. |
| <a name="gwt-32"></a>GWT-32 · [FR-05](#fr-05) | Zalogowany klient zna identyfikator cudzego opłaconego wypożyczenia bez daty aktywacji. | Klient żąda odtworzenia w ramach tego wypożyczenia. | System odmawia dostępu. Nie powstaje seans, a okres 72 godzin właściciela nie zaczyna biec. |

### Wymagania dodatkowe

Wymagania Should Have i Could Have rozwijają katalog oraz pracę redakcji. Gość i klient mogą filtrować i sortować tylko publiczne wyniki. Wycofanie, korekta, dziennik i podgląd są dostępne wyłącznie po zalogowaniu z uprawnieniami redaktora katalogu. Zasady dostępu do zamówień, płatności i wypożyczeń wynikają z [macierzy uprawnień](#uprawnienia).

#### FR-10: Przedterminowe wycofanie oferty

<a name="fr-10"></a>[MOD-06](01_karta_projektu.md#mod-06) · [INT-03](01_karta_projektu.md#int-03) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-10)

Wycofanie dotyczy oferty w katalogu. Termin wypożyczenia biegnie według [RB-03](#rb-03) i [RB-04](#rb-04). Skutki wycofania dla wcześniej opłaconych wypożyczeń pozostają do uzgodnienia zgodnie z [RB-06](#rb-06). Nie zakładamy automatycznego anulowania, zwrotu ani skrócenia dostępu. Sposób ustalania planowanego końca dostępności oferty wymaga uzgodnienia.

<a name="gwt-33"></a>**GWT-33**

- **Given** Zalogowany redaktor ma opublikowaną ofertę filmu „Latarnia”, nadal dostępną do zamówienia.
- **When** Redaktor wycofuje ofertę.
- **Then** Oferta znika z wyników wyszukiwania. Nawet przy otwartej wcześniej stronie oferty system odrzuca złożenie nowego zamówienia.

#### FR-11: Filtrowanie katalogu według gatunku

<a name="fr-11"></a>[MOD-02](01_karta_projektu.md#mod-02) · [INT-02](01_karta_projektu.md#int-02) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-11)

Przyjęto gatunek jako pierwszy filtr. Lista gatunków i ewentualne inne kryteria wymagają uzgodnienia. Filtr zawęża publiczne wyniki zgodnie z [FR-01](#fr-01).

<a name="gwt-34"></a>**GWT-34**

- **Given** W katalogu są opublikowane oferty komedii „Latarnia” i dramatu „Północny brzeg”. Inna komedia ma ofertę roboczą.
- **When** Gość wybiera gatunek „komedia”.
- **Then** Wyniki zawierają wyłącznie opublikowaną ofertę filmu „Latarnia” z jej ceną.

#### FR-12: Korekta opisu opublikowanej oferty

<a name="fr-12"></a>[MOD-06](01_karta_projektu.md#mod-06) · [INT-03](01_karta_projektu.md#int-03) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-12)

Korekta obejmuje opis filmu. Zmiana ceny i zasady dotyczące kwoty zamówienia pozostają odrębnymi zagadnieniami zgodnie z [RB-01](#rb-01). Operacja nie nadaje redaktorowi dostępu do danych klientów.

<a name="gwt-35"></a>**GWT-35**

- **Given** „Latarnia” jest opublikowana za 9 zł, a jej opis zawiera błędny rok premiery.
- **When** Zalogowany redaktor poprawia rok w opisie filmu.
- **Then** Publiczna oferta pokazuje poprawiony opis. Cena nadal wynosi 9 zł, a istniejące zamówienia i wypożyczenia zachowują swój stan.

#### FR-13: Sortowanie wyników według tytułu

<a name="fr-13"></a>[MOD-02](01_karta_projektu.md#mod-02) · [INT-02](01_karta_projektu.md#int-02) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-13)

Przyjęto porządek alfabetyczny według tytułu. Obsługa remisów i dodatkowe klucze sortowania wymagają uzgodnienia.

<a name="gwt-36"></a>**GWT-36**

- **Given** W wynikach są dwie różne opublikowane oferty w kolejności „Północny brzeg”, „Latarnia”.
- **When** Gość wybiera sortowanie tytułów od A do Z.
- **Then** Lista pokazuje film „Latarnia” przed filmem „Północny brzeg”. Zestaw ofert i ich ceny są takie same jak przed sortowaniem.

#### FR-14: Dziennik działań redaktora

<a name="fr-14"></a>[MOD-06](01_karta_projektu.md#mod-06) · [INT-03](01_karta_projektu.md#int-03) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-14)

Przyjęto wgląd we własne wpisy redaktora. Wystarczą zdarzenia publikacji z [FR-07](#fr-07). Zakres innych działań, dostęp do wpisów innych redaktorów i okres przechowywania wymagają uzgodnienia. Dziennik nie zawiera zamówień, płatności ani historii klientów.

<a name="gwt-37"></a>**GWT-37**

- **Given** Zalogowana redaktorka opublikowała „Latarnię” o 10:00 UTC. Inny redaktor opublikował „Północny brzeg” o 11:00 UTC. To jedyne publikacje.
- **When** Redaktorka otwiera swój dziennik.
- **Then** Widnieje jeden wpis z ofertą „Latarnia”, działaniem „Publikacja” i czasem 10:00 UTC. Wpis drugiego redaktora oraz dane klientów są niedostępne.

#### FR-15: Podgląd oferty przed publikacją

<a name="fr-15"></a>[MOD-06](01_karta_projektu.md#mod-06) · [INT-03](01_karta_projektu.md#int-03) · [Wiersz w matrycy](06_macierz_sledzenia.md#wiersz-fr-15)

Podgląd dotyczy danych oferty widocznych w katalogu. Nie udziela zgody na odtworzenie i nie uruchamia transmisji. Publikacja w [FR-07](#fr-07) może nastąpić bez podglądu.

<a name="gwt-38"></a>**GWT-38**

- **Given** Zalogowany redaktor przygotował w formularzu tytuł „Latarnia”, opis i cenę 9 zł. Oferta nie została opublikowana.
- **When** Redaktor otwiera podgląd.
- **Then** Widzi tytuł, opis i cenę 9 zł. Publiczny katalog nadal nie pokazuje tej oferty i nie można jej zamówić.

### Ocena INVEST

**Must Have.** Dane testowe i symulator operatora płatności pozwalają pracować nad każdą historią osobno (I). Tabela wskazuje, co trzeba przygotować, co pozostaje do uzgodnienia (N) i jaką pojedynczą zmianę należy oszacować (E/S). Wartość dla aktora (V) określa część „aby” w [zestawieniu](#zestawienie). Odnośniki do historii prowadzą do scenariuszy akceptacji (T).

| Historia | Co wystarczy przygotować? | Co wymaga uzgodnienia? | Zakres do oszacowania |
|---|---|---|---|
| [FR-01](#fr-01) | Katalog z ofertami | Sposób dopasowania tytułu | Jedno wyszukanie z ceną lub pustą listą |
| [FR-02](#fr-02) | Konto z ustaloną rolą | Identyfikator logowania i drugi składnik dla redaktora | Jedna próba logowania i dostęp zgodny z rolą |
| [FR-03](#fr-03) | Sesja klienta i dostępna oferta | Akceptacja zmienionej ceny | Zamówienie jednego filmu |
| [FR-04](#fr-04) | Zamówienie i symulator operatora | Obsługa spóźnionego potwierdzenia | Wynik jednej próby płatności i decyzja o przyznaniu prawa |
| [FR-05](#fr-05) | Konto z prawem do filmu lub bez niego | Skutki awarii po pierwszej zgodzie | Decyzja o pierwszym odtworzeniu i ustalenie terminu |
| [FR-06](#fr-06) | Wolny lub zajęty identyfikator | Wymagane dane rejestracyjne | Utworzenie konta klienta lub odmowa |
| [FR-07](#fr-07) | Konto redaktora i dane filmu | Rozpoznawanie duplikatów i zasady kontroli ceny | Publikacja jednej oferty lub odrzucenie zapisu |
| [FR-08](#fr-08) | Aktywne wypożyczenie i kontrolowany zegar | Sposób przerwania transmisji u dostawcy | Egzekwowanie terminu przy wznowieniu i w trakcie seansu |
| [FR-09](#fr-09) | Zamówienia dwóch klientów w różnych stanach | Sposób prezentacji czasu do końca | Odczyt własnej historii i odmowa dostępu do cudzego zamówienia |

**Should Have i Could Have.**

<a name="invest-fr-10-15"></a>Dla każdej z sześciu historii sprawdzono niezależność od pozostałych funkcji dodatkowych, możliwość uzgodnienia szczegółów, wartość dla aktora, zakres do oszacowania, wielkość i testowalność. Kolumna E/S wskazuje zadanie, które można oszacować osobno. Szczegóły wymienione w kolumnie N pozostają otwarte.

| Historia | I · Niezależność | N · Do uzgodnienia | V · Wartość | E/S · Zakres i wielkość | T · Test |
|---|---|---|---|---|---|
| [FR-10](#fr-10) | Wystarcza oferta opublikowana w FR-07. | Sposób wskazania planowanego końca i obsługi już opłaconych zamówień do uzgodnienia. | Redakcja może wstrzymać nowe zamówienia. | Jedna zmiana dostępności pojedynczej oferty. | GWT-33 sprawdza widoczność i możliwość zamówienia. |
| [FR-11](#fr-11) | Wystarcza publiczny katalog z FR-01. Sortowanie jest osobną funkcją. | Zestaw gatunków i sposób ich wyboru do uzgodnienia. | Gość przegląda mniej wyników. | Jeden filtr na opublikowanych ofertach. | GWT-34 sprawdza wyniki dla jednego gatunku. |
| [FR-12](#fr-12) | Wystarcza opublikowana oferta z FR-07. | Pola opisu i sposób ich edycji do uzgodnienia. | Widz otrzymuje poprawne informacje. | Jedna korekta opisu bez zmiany warunków handlowych. | GWT-35 porównuje opis, cenę i stan zamówień. |
| [FR-13](#fr-13) | Wystarcza lista wyników z FR-01. Filtrowanie jest osobną funkcją. | Dalsze klucze sortowania i kolejność przy tym samym tytule do uzgodnienia. | Gość łatwiej odnajduje znany tytuł. | Jeden porządek, bez zmiany zbioru ofert. | GWT-36 porównuje kolejność i zawartość listy. |
| [FR-14](#fr-14) | Wystarcza zdarzenie publikacji z FR-07. | Zakres wpisów, dostęp i okres przechowywania do uzgodnienia. | Redaktor może sprawdzić czas własnej publikacji. | Jeden widok własnych zdarzeń publikacji. | GWT-37 sprawdza pola wpisu i zakres widoczności. |
| [FR-15](#fr-15) | Wystarczą dane formularza FR-07. | Forma podglądu do uzgodnienia. | Redaktor może wykryć pomyłkę przed publikacją. | Jeden podgląd danych oferty. | GWT-38 sprawdza treść i brak publikacji. |

### Zakres Must Have

<a name="zakres-bez-funkcji-dodatkowych"></a>Do wyszukania i wybrania filmu wystarcza podstawowy katalog w [FR-01](#fr-01). Konto, zamówienie i płatność korzystają z [FR-02](#fr-02), [FR-03](#fr-03), [FR-04](#fr-04) i [FR-06](#fr-06). Redaktor może opublikować ofertę w [FR-07](#fr-07) bez podglądu, dziennika, korekty i przedterminowego wycofania. Przyznanie prawa, pierwsza zgoda, wygaśnięcie i historia działają w [FR-04](#fr-04), [FR-05](#fr-05), [FR-08](#fr-08) i [FR-09](#fr-09) również przy wyłączonych FR-10–FR-15.

### Won't Have w tej wersji

<a name="wylaczenia-wont"></a>Poniższe granice odsyłają do istniejących wyłączeń w karcie projektu. Zestawienie funkcjonalne obejmuje 15 historii.

- [OUT-01](01_karta_projektu.md#out-01) — Zakup filmu na stałe.
- [OUT-02](01_karta_projektu.md#out-02) — Abonamenty i seriale.
- [OUT-03](01_karta_projektu.md#out-03) — Własna transmisja wideo, DRM i transkodowanie.
- [OUT-04](01_karta_projektu.md#out-04) — Samodzielne rozliczanie transakcji przez wypożyczalnię, automatyczne zwroty i moduł obsługi zgłoszeń.
- [OUT-05](01_karta_projektu.md#out-05) — Natywne aplikacje mobilne i oglądanie offline.

### Zestawienie

Podział MoSCoW obejmuje 9 Must Have (60%), 3 Should Have (20%) i 3 Could Have (20%). Identyfikator historii prowadzi do kryteriów akceptacji. Źródłem potrzeby jest opis interesariusza w karcie projektu. [Matryca](06_macierz_sledzenia.md#wiersz-fr-01) wskazuje cel biznesowy i wynik do sprawdzenia.

W FR-02 klient loguje się, by uzyskać dostęp do zamówień. Ten sam proces uwierzytelnienia umożliwia redaktorowi katalogu dostęp do publikacji ([GWT-20](#gwt-20)). FR-09 łączy wynik płatności z informacją o czasie wypożyczenia.

| ID | Tytuł | User Story | Aktor i źródło potrzeby | Priorytet | Proces | Moduł |
|---|---|---|---|---|---|---|
| [FR-01](#fr-01) | Wyszukanie filmu | Jako gość chcę wyszukać film po tytule, aby poznać cenę wypożyczenia przed założeniem konta. | [Gość](#act-01) · [INT-02](01_karta_projektu.md#int-02) | Must Have | [PROC-01](#proc-01) | [MOD-02](01_karta_projektu.md#mod-02) |
| [FR-02](#fr-02) | Logowanie | Jako klient chcę zalogować się na swoje konto, aby uzyskać dostęp do własnych zamówień. | [Klient](#act-02), [Redaktor katalogu](#act-03) · [INT-02](01_karta_projektu.md#int-02), [INT-03](01_karta_projektu.md#int-03) | Must Have | [PROC-01](#proc-01), [PROC-03](#proc-03) | [MOD-01](01_karta_projektu.md#mod-01) |
| [FR-03](#fr-03) | Złożenie zamówienia | Jako klient chcę zamówić wypożyczenie wybranego filmu, aby przed zapłatą sprawdzić tytuł i kwotę należności. | [Klient](#act-02) · [INT-02](01_karta_projektu.md#int-02) | Must Have | [PROC-01](#proc-01) | [MOD-03](01_karta_projektu.md#mod-03) |
| [FR-04](#fr-04) | Płatność za zamówienie | Jako klient chcę opłacić swoje zamówienie, aby uzyskać prawo do uruchomienia filmu. | [Klient](#act-02) · [INT-02](01_karta_projektu.md#int-02), [INT-05](01_karta_projektu.md#int-05) | Must Have | [PROC-01](#proc-01) | [MOD-04](01_karta_projektu.md#mod-04) |
| [FR-05](#fr-05) | Pierwsze odtworzenie filmu | Jako klient chcę uruchomić opłacony film, aby wykorzystać pełne 72 godziny na oglądanie od pierwszej zgody na odtworzenie. | [Klient](#act-02) · [INT-02](01_karta_projektu.md#int-02) | Must Have | [PROC-02](#proc-02) | [MOD-05](01_karta_projektu.md#mod-05) |
| [FR-06](#fr-06) | Rejestracja konta klienta | Jako gość chcę założyć konto klienta, aby móc zamówić wybrany film we własnym imieniu. | [Gość](#act-01) · [INT-02](01_karta_projektu.md#int-02) | Must Have | [PROC-01](#proc-01) | [MOD-01](01_karta_projektu.md#mod-01) |
| [FR-07](#fr-07) | Publikacja oferty filmu | Jako redaktor katalogu chcę opublikować ofertę filmu z opisem i ceną, aby widz mógł znaleźć film i zamówić go za podaną kwotę. | [Redaktor katalogu](#act-03) · [INT-03](01_karta_projektu.md#int-03) | Must Have | [PROC-03](#proc-03) | [MOD-06](01_karta_projektu.md#mod-06) |
| [FR-08](#fr-08) | Wygaśnięcie dostępu do filmu | Jako klient chcę móc wznowić seans do chwili wygaśnięcia wypożyczenia, aby wykorzystać opłacony czas i wiedzieć, kiedy dostęp się kończy. | [Klient](#act-02) · [INT-02](01_karta_projektu.md#int-02), [INT-06](01_karta_projektu.md#int-06) | Must Have | [PROC-02](#proc-02) | [MOD-05](01_karta_projektu.md#mod-05) |
| [FR-09](#fr-09) | Historia wypożyczeń i stan zamówienia | Jako klient chcę sprawdzić w historii stan własnego zamówienia, aby ustalić, czy mogę już obejrzeć film i ile czasu mi pozostało. | [Klient](#act-02) · [INT-02](01_karta_projektu.md#int-02) | Must Have | [PROC-01](#proc-01), [PROC-02](#proc-02) | [MOD-03](01_karta_projektu.md#mod-03) |
| [FR-10](#fr-10) | Przedterminowe wycofanie oferty | Jako redaktor katalogu chcę wycofać opublikowaną ofertę przed planowanym końcem jej dostępności, aby wstrzymać przyjmowanie nowych zamówień. | [Redaktor katalogu](#act-03) · [INT-03](01_karta_projektu.md#int-03) | Should Have | [PROC-03](#proc-03) | [MOD-06](01_karta_projektu.md#mod-06) |
| [FR-11](#fr-11) | Filtrowanie katalogu według gatunku | Jako gość chcę zawęzić katalog do wybranego gatunku, aby szybciej znaleźć film, który mnie interesuje. | [Gość](#act-01) · [INT-02](01_karta_projektu.md#int-02) | Should Have | [PROC-01](#proc-01) | [MOD-02](01_karta_projektu.md#mod-02) |
| [FR-12](#fr-12) | Korekta opisu opublikowanej oferty | Jako redaktor katalogu chcę poprawić opis opublikowanej oferty, aby widz otrzymał poprawne informacje o filmie. | [Redaktor katalogu](#act-03) · [INT-03](01_karta_projektu.md#int-03) | Should Have | [PROC-03](#proc-03) | [MOD-06](01_karta_projektu.md#mod-06) |
| [FR-13](#fr-13) | Sortowanie wyników według tytułu | Jako gość chcę uporządkować wyniki według tytułu, aby szybciej odnaleźć konkretną ofertę na liście. | [Gość](#act-01) · [INT-02](01_karta_projektu.md#int-02) | Could Have | [PROC-01](#proc-01) | [MOD-02](01_karta_projektu.md#mod-02) |
| [FR-14](#fr-14) | Dziennik działań redaktora | Jako redaktor katalogu chcę zobaczyć zapis własnych publikacji, aby móc sprawdzić, kiedy dana oferta trafiła do katalogu. | [Redaktor katalogu](#act-03) · [INT-03](01_karta_projektu.md#int-03) | Could Have | [PROC-03](#proc-03) | [MOD-06](01_karta_projektu.md#mod-06) |
| [FR-15](#fr-15) | Podgląd oferty przed publikacją | Jako redaktor katalogu chcę zobaczyć podgląd tytułu, opisu i ceny przed publikacją, aby wykryć pomyłkę przed udostępnieniem oferty widzom. | [Redaktor katalogu](#act-03) · [INT-03](01_karta_projektu.md#int-03) | Could Have | [PROC-03](#proc-03) | [MOD-06](01_karta_projektu.md#mod-06) |

## 2.4. Wymagania niefunkcjonalne (ISO/IEC 25010)

<!--
Charakterystyki ISO/IEC 25010: przydatność funkcjonalna, wydajność, kompatybilność, użyteczność (interaction capability),
niezawodność, bezpieczeństwo, utrzymywalność, przenaszalność (flexibility), [w wersji 2023 także: safety].
Każde NFR: wartość + jednostka + warunki + sposób weryfikacji. ZŁE: "System ma być szybki".
-->

<a name="jakosc"></a>**Propozycje do uzgodnienia z zamawiającym.** Zespół proponuje poniższe priorytety, progi i warunki pomiaru. Nazwy pięciu charakterystyk pochodzą z ISO/IEC 25010:2023. Wartości w tabeli są kryteriami odbioru na część 2 projektu. Pomiarów jeszcze nie przeprowadzono.

| ID i wymaganie | Charakterystyka | Priorytet | Miara i próg | Weryfikacja | Źródło wartości |
|---|---|---|---|---|---|
| <a name="nfr-01"></a>[NFR-01](06_macierz_sledzenia.md#wiersz-nfr-01) Wyszukanie filmu | Wydajność | Should | p95 czasu odpowiedzi ≤ 500 ms | [Test obciążeniowy](#pomiar-01) | Przykład z S03 §6.4, wielkość katalogu proponuje zespół. |
| <a name="nfr-02"></a>[NFR-02](06_macierz_sledzenia.md#wiersz-nfr-02) Decyzja o odtworzeniu | Wydajność | Must | p95 czasu decyzji ≤ 1 s przy 50 żądaniach/s | [Pomiar API](#pomiar-02) | Zespół proponuje limit oczekiwania na zgodę lub odmowę w PROC-02. |
| <a name="nfr-03"></a>[NFR-03](06_macierz_sledzenia.md#wiersz-nfr-03) Dostępność API | Niezawodność | Must | ≥ 99,5% udanych prób w miesiącu | [Monitoring](#pomiar-03) | Próg z przykładu S03 §6.4, zespół proponuje pomiar całodobowy. |
| <a name="nfr-04"></a>[NFR-04](06_macierz_sledzenia.md#wiersz-nfr-04) Odtworzenie po utracie bazy | Niezawodność | Must | Czas przywrócenia usługi (RTO) ≤ 2 h **i** maksymalny okres utraty danych (RPO) ≤ 15 min | [Próba odtworzenia](#pomiar-04) | Zespół proponuje RTO na podstawie budżetu NFR-03 i RPO według przykładu S09, wzór 2. |
| <a name="nfr-05"></a>[NFR-05](06_macierz_sledzenia.md#wiersz-nfr-05) Poufność zamówień | Bezpieczeństwo | Must | 100/100 odmów i 0 ujawnień danych | [Kontrola dostępu](#pomiar-05) | Zakaz wynika z [FR-09](#fr-09). Wielkość próby proponuje zespół. |
| <a name="nfr-06"></a>[NFR-06](06_macierz_sledzenia.md#wiersz-nfr-06) Drugi składnik logowania redaktora | Bezpieczeństwo | Must | 100% poprawnie obsłużonych prób (20/20) | [Test logowania](#pomiar-06) | Zespół proponuje dodatkową ochronę kont z prawem publikacji. |
| <a name="nfr-07"></a>[NFR-07](06_macierz_sledzenia.md#wiersz-nfr-07) Odczyt pozostałego czasu | Zdolność interakcji | Should | Co najmniej 4 z 5 osób odpowiadają poprawnie w ciągu 30 s | [Obserwacja](#pomiar-07) | Zespół proponuje limit dla jednego zadania z FR-09. Liczebność grupy według S03 §6.4. |
| <a name="nfr-08"></a>[NFR-08](06_macierz_sledzenia.md#wiersz-nfr-08) Obsługa przeglądarek | Elastyczność | Should | 9/9 historii Must Have w każdej z 6 wersji przeglądarek | [Test zgodności](#pomiar-08) | Zespół proponuje trzy przeglądarki dla [OGR-01](01_karta_projektu.md#ogr-01) i po dwie wersje według S03 §6.4. |

Wartości z przykładów pochodzą z materiałów kursu S03 §6.4 (wymagania niefunkcjonalne) i S09, wzór 2 (miary i warunki pomiaru). Proponowane obciążenie i liczebność prób wymagają potwierdzenia. [CEL-01](01_karta_projektu.md#cel-01) mierzy czas od potwierdzenia zapłaty do przyznania prawa. Pomiar [NFR-02](#pomiar-02) zaczyna się później, gdy klient żąda odtworzenia.

### Warunki pomiaru i decyzja o odbiorze

Przed próbą zapisujemy wersję aplikacji, konfigurację środowiska i zestaw danych. Poza monitoringiem produkcyjnym korzystamy ze środowiska testowego i danych fikcyjnych. Porównujemy wartości bez zaokrąglania. Wynik na granicy spełnia próg. Niepełna próba nie wystarcza do potwierdzenia wymagania.

<a name="pomiar-01"></a>**NFR-01 — wyszukiwanie.** W katalogu 10 000 filmów 100 użytkowników równocześnie wyszukuje po 100 tytułów, po jednym żądaniu naraz na osobę. Połowa zapytań ma zwrócić jedną ofertę z właściwą ceną, połowa pustą listę. Porównujemy odpowiedzi z danymi katalogu. Po uporządkowaniu 10 000 czasów odpowiedzi od najkrótszego do najdłuższego odczytujemy wartość na pozycji 9500.

<a name="pomiar-02"></a>**NFR-02 — decyzja.** Przez 10 min wysyłamy co sekundę 25 żądań pierwszego odtworzenia opłaconego filmu z wolnym miejscem i 25 prób wznowienia po wygaśnięciu. Każde żądanie dotyczy innego wypożyczenia. Wśród 30 000 czasów odpowiedzi odczytujemy wartość na pozycji 28 500. Mierzymy do otrzymania decyzji, bez pobierania filmu. Zgodnie z [RB-03](#rb-03) od pierwszej zgody na odtworzenie biegną 72 godziny. Odmowa nie zmienia terminu.

Dla obu testów wydajności mierzymy czas od wysłania żądania przez generator w sieci lokalnej API do odebrania całej odpowiedzi. Stosujemy p95 według pozycji ⌈0,95 × liczba żądań⌉, licząc od 1. Błąd, niezgodny wynik lub brak odpowiedzi po 5 s liczymy jako czas nieskończony. Poprawna odmowa jest prawidłową odpowiedzią. Spełnienie progu czasu nie zwalnia z kontroli poprawności funkcji.

<a name="pomiar-03"></a>**NFR-03 — dostępność.** W każdej minucie miesiąca kalendarzowego UTC zewnętrzna sonda odczytuje przez API stan własnego, opłaconego zamówienia kontrolnego, dla którego nie rozpoczęto seansu. Próba udaje się, jeśli w ciągu 5 s sonda otrzyma stan „opłacone” oraz informację o prawie do filmu bez rozpoczętego odliczania. Dzielimy liczbę sukcesów przez liczbę wszystkich minut miesiąca i mnożymy przez 100%. Brak próbki, błąd lub przekroczenie czasu oznaczają nieudaną próbę. Wliczamy prace serwisowe.

<a name="pomiar-04"></a>**NFR-04 — awaria bazy.** W ciągu godziny poprzedzającej symulowaną utratę bazy zapisujemy co minutę serię zamówień, wyników płatności i decyzji o odtworzeniu. Poza bazą przechowujemy wzorzec z czasami zapisów. Od chwili awarii mierzymy czas do odtworzenia bazy, uzgodnienia płatności z symulatorem operatora i pierwszej udanej próby z NFR-03 w środowisku testowym. Wliczamy wykrycie awarii. Jeśli usługa nie wróci w ciągu 2 h, próba kończy się niepowodzeniem. Przed uzupełnieniem danych z zewnątrz wyznaczamy ostatnią minutę, do której zachował się pełny ciąg zapisów. Od czasu awarii odejmujemy czas ostatniego zapisu w tym ciągu. Brak pełnego punktu odtworzenia lub przekroczenie choć jednego limitu oznacza niepowodzenie.

**Wspólny budżet.** W miesiącu liczącym 28 dni przypada 40 320 prób. Próg 99,5% dopuszcza najwyżej 201 nieudanych prób. Jeżeli jedna awaria pochłonie 120 prób, pozostaje 81 na pozostałe przerwy. Dwie takie awarie przekroczą budżet, nawet gdy każda z osobna spełni RTO.

<a name="pomiar-05"></a>**NFR-05 — cudze zamówienie.** Dla 100 par kont sprawdzamy najpierw, czy właściciel odczytuje swoje zamówienie. Następnie drugi klient z każdej pary żąda tego samego zamówienia. Wymagamy 100 jawnych odmów bez żadnego z pól wymienionych w [GWT-18](#gwt-18). Błąd usługi nie jest odmową.

<a name="pomiar-06"></a>**NFR-06 — konto redaktora.** Każdą próbę zaczynamy bez sesji, z poprawnym pierwszym składnikiem. We wszystkich 20 próbach system ma zażądać drugiego składnika. W 10 próbach dostęp do publikacji ma być możliwy dopiero po poprawnym potwierdzeniu. W 5 próbach z błędnym potwierdzeniem i 5 bez niego dostęp ma pozostać zablokowany. Sprawdzamy to próbą wejścia do formularza publikacji po każdej z 20 prób logowania. Po przyjęciu propozycji poprawne dane w [GWT-20](#gwt-20) obejmą oba składniki. Test nie dotyczy kont klientów.

<a name="pomiar-07"></a>**NFR-07 — czas do końca.** Pięć osób korzystających z wypożyczalni po raz pierwszy zaczyna po zalogowaniu na stronie katalogu. Każda ma dane z [GWT-17](#gwt-17) i zegar zatrzymany w piątek o 18:00 UTC. Od polecenia „Sprawdź, ile czasu pozostało na obejrzenie filmu z zamówienia A” do pierwszej odpowiedzi mierzymy czas stoperem. Liczymy tylko odpowiedzi „2 godziny” lub równoważne, bez podpowiedzi.

<a name="pomiar-08"></a>**NFR-08 — przeglądarki.** Na tym samym komputerze z Windows 11 w dniu rozpoczęcia testu zapisujemy numery bieżącego i poprzedniego stabilnego wydania głównego Chrome, Firefox i Edge. W każdej wersji na czystym profilu wykonujemy GWT-01–GWT-18, przywracając dane przed każdym scenariuszem. Historia zalicza próbę, gdy oba scenariusze podstawowe kończą się zgodnie z opisem. Łącznie trzeba zaliczyć 54 kombinacje historii i wersji przeglądarki, czyli 108 scenariuszy z oczekiwanym wynikiem. Brak wyniku w jednej wersji wyklucza potwierdzenie zgodności.

[Matryca śledzenia](06_macierz_sledzenia.md#wiersz-nfr-01) łączy pomiary z celami biznesowymi i modułami. Do uzgodnienia pozostają także profil obciążenia, sposób monitorowania, zakres drugiego składnika i lista wspieranych przeglądarek.
