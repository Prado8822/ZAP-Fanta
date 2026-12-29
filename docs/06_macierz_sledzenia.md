# 6. Matryca Śledzenia Wymagań (Traceability Matrix)

<!--
Właściciel wiodący: QA / Tech Writer. Aktualizuje ją autor każdego PR zmieniającego wymagania lub elementy projektu.
Minimum: 100% FR "Must" i 100% NFR ma powiązanie z co najmniej jednym elementem architektury/danych/sekwencji.
Typowe błędy: macierz uzupełniana w ostatniej chwili i niezgodna z treścią; ID nieistniejące w rozdziałach;
"osierocone" wymagania (brak realizacji) lub "osierocone" elementy projektu (brak wymagania, które uzasadnia ich istnienie).
-->

## Granice MVP

Punktem wyjścia jest [karta projektu](01_karta_projektu.md). Każdy wiersz wskazuje, jak rozpoznać wynik działania modułu i które wyłączenia ograniczają jego zakres. Odnośniki prowadzą do definicji w rozdziale 1.3.

| Moduł | Warunek lub dane wejściowe | Wynik do sprawdzenia | Granica zakresu |
|---|---|---|---|
| [MOD-01](01_karta_projektu.md#mod-01) Konto | Gość rejestruje konto i loguje się. | Klient ma dostęp do własnej historii w [MOD-03](01_karta_projektu.md#mod-03). Uprawnienia redaktora warunkują publikację w [MOD-06](01_karta_projektu.md#mod-06). | [OUT-05](01_karta_projektu.md#out-05) — logowanie online, bez dedykowanej aplikacji mobilnej |
| [MOD-02](01_karta_projektu.md#mod-02) Katalog | Oferta opublikowana w [MOD-06](01_karta_projektu.md#mod-06) | Widz znajduje pojedynczy film i widzi cenę wypożyczenia przed złożeniem zamówienia w [MOD-03](01_karta_projektu.md#mod-03). | [OUT-01](01_karta_projektu.md#out-01), [OUT-02](01_karta_projektu.md#out-02) — pojedyncze wypożyczenie |
| [MOD-03](01_karta_projektu.md#mod-03) Zamówienie | Konto z [MOD-01](01_karta_projektu.md#mod-01) i oferta z [MOD-02](01_karta_projektu.md#mod-02) | Zamówienie łączy klienta, film i kwotę dla [MOD-04](01_karta_projektu.md#mod-04). Historia klienta pokazuje wynik płatności z [MOD-04](01_karta_projektu.md#mod-04) oraz termin z [MOD-05](01_karta_projektu.md#mod-05) po aktywacji. | [OUT-01](01_karta_projektu.md#out-01), [OUT-02](01_karta_projektu.md#out-02) — jedna opłata za czasowy dostęp do jednego filmu |
| [MOD-04](01_karta_projektu.md#mod-04) Płatność | Zamówienie z [MOD-03](01_karta_projektu.md#mod-03) i wynik transakcji od operatora | Potwierdzona zapłata daje prawo do uruchomienia filmu w [MOD-05](01_karta_projektu.md#mod-05). Odliczanie 72 godzin jeszcze się nie rozpoczęło. | [OUT-04](01_karta_projektu.md#out-04) — rozliczenie po stronie operatora, spory poza systemem |
| [MOD-05](01_karta_projektu.md#mod-05) Odtwarzanie | Tożsamość z [MOD-01](01_karta_projektu.md#mod-01) i opłacone wypożyczenie z [MOD-04](01_karta_projektu.md#mod-04) | Pierwsza zgoda na odtworzenie ustala termin wygaśnięcia. Ponowne uruchomienie filmu nie zmienia tego terminu. | [OUT-03](01_karta_projektu.md#out-03), [OUT-05](01_karta_projektu.md#out-05) — transmisja u dostawcy, kontrola dostępu online |
| [MOD-06](01_karta_projektu.md#mod-06) Redakcja | Redaktor zalogowany w [MOD-01](01_karta_projektu.md#mod-01), opis filmu i cena | Po publikacji oferta pojawia się w [MOD-02](01_karta_projektu.md#mod-02) i można ją wybrać w [MOD-03](01_karta_projektu.md#mod-03). | [OUT-01](01_karta_projektu.md#out-01), [OUT-02](01_karta_projektu.md#out-02), [OUT-03](01_karta_projektu.md#out-03) — publikacja oferty wypożyczenia pojedynczego filmu, bez przetwarzania wideo |

### Przykład kontroli granicy 72 godzin

<a name="granica-czasu"></a>Wszystkie godziny podano w UTC. W przykładzie zakładamy, że klient może odłożyć pierwszy seans do następnego dnia.

1. W poniedziałek o 18.00 operator potwierdza płatność ([MOD-04](01_karta_projektu.md#mod-04)). Odliczanie jeszcze się nie zaczyna.
2. We wtorek o 19.55 system odmawia dostępu. Dopiero o 20.00 po raz pierwszy zezwala na odtworzenie ([MOD-05](01_karta_projektu.md#mod-05)). Od tej chwili biegną 72 godziny.
3. Wznowienie seansu w czwartek nie przesuwa terminu widocznego w historii ([MOD-03](01_karta_projektu.md#mod-03)).
4. W piątek o 20.00 wypożyczenie wygasa. System odmawia kolejnego uruchomienia.

## 6.1. Wymagania funkcjonalne

Każdy identyfikator FR prowadzi do kryteriów akceptacji w rozdziale 2.3. Pierwszy scenariusz w parze opisuje powodzenie, drugi — brak wyniku lub odmowę.

| Wymaganie | Moduł | Tytuł | Priorytet | Wynik do sprawdzenia | Scenariusze |
|---|---|---|---|---|---|
| <a name="wiersz-fr-01"></a>[FR-01](02_wymagania.md#fr-01) | [MOD-02](01_karta_projektu.md#mod-02) | Wyszukanie filmu | Must Have | Oferta i cena albo informacja o braku wyników. | [GWT-01](02_wymagania.md#gwt-01), [GWT-02](02_wymagania.md#gwt-02) |
| <a name="wiersz-fr-02"></a>[FR-02](02_wymagania.md#fr-02) | [MOD-01](01_karta_projektu.md#mod-01) | Logowanie | Must Have | Dostęp do własnych zamówień tylko po udanym logowaniu. | [GWT-03](02_wymagania.md#gwt-03), [GWT-04](02_wymagania.md#gwt-04) |
| <a name="wiersz-fr-03"></a>[FR-03](02_wymagania.md#fr-03) | [MOD-03](01_karta_projektu.md#mod-03) | Złożenie zamówienia | Must Have | Zamówienie jednego filmu z kwotą do zapłaty albo odmowa złożenia zamówienia. | [GWT-05](02_wymagania.md#gwt-05), [GWT-06](02_wymagania.md#gwt-06) |
| <a name="wiersz-fr-04"></a>[FR-04](02_wymagania.md#fr-04) | [MOD-04](01_karta_projektu.md#mod-04) | Płatność za zamówienie | Must Have | Tylko potwierdzona zapłata daje prawo do uruchomienia filmu. Ani potwierdzenie, ani odrzucenie płatności nie rozpoczyna odliczania. | [GWT-07](02_wymagania.md#gwt-07), [GWT-08](02_wymagania.md#gwt-08) |
| <a name="wiersz-fr-05"></a>[FR-05](02_wymagania.md#fr-05) | [MOD-05](01_karta_projektu.md#mod-05) | Pierwsze odtworzenie filmu | Must Have | Pierwsza zgoda wyznacza termin wygaśnięcia po 72 godzinach. Odmowa nie uruchamia odliczania, a kolejna zgoda nie przesuwa terminu. | [GWT-09](02_wymagania.md#gwt-09), [GWT-10](02_wymagania.md#gwt-10) |

Powiązania z celami, modelami procesów, architekturą, API, danymi i sekwencjami uzupełnimy po ich opracowaniu.

<!-- Układ tabeli dla wymagań funkcjonalnych z rozdziału 2.3.
| ID Wymagania | Moduł | Opis skrócony | Priorytet | Proces | Element Architektury (C4/API) | Tabela w ERD | Diagram Sekwencji | Cel (CEL) |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
-->

## 6.2. Wymagania niefunkcjonalne

Każdemu mierzalnemu wymaganiu z rozdziału 2.4 przypiszemy rozwiązanie projektowe i sposób weryfikacji.

<!-- Układ tabeli dla wymagań niefunkcjonalnych z rozdziału 2.4.
| ID Wymagania | Opis skrócony | Element architektury / rozwiązanie | Rozdział / ADR | Sposób weryfikacji |
| :--- | :--- | :--- | :--- | :--- |
-->

## 6.3. Kontrola pokrycia

| Miara | Wynik dla v0.1 w przygotowaniu |
|---|---|
| Moduły z opisanym wynikiem | 6 z 6 |
| Wyłączenia powiązane z co najmniej jednym modułem | 5 z 5 |
| Historie Must Have z przypisanym modułem i dwoma scenariuszami | 5 z 5, łącznie 10 scenariuszy |
| Wymagania Must Have z powiązaniem z architekturą, danymi lub sekwencją | 0 z 5. Rozdziały 3 i 4 pozostają do opracowania. |
| Pokrycie wymagań niefunkcjonalnych | Do oceny po opracowaniu rozdziału 2.4 i rozwiązań projektowych. |
| Elementy architektury i tabele ERD bez powiązania z wymaganiem | Do sprawdzenia po opracowaniu rozdziałów 3 i 4. |

Powiązania modułów z wyłączeniami opisują zakres MVP. Przy obliczaniu pokrycia wymagań uwzględnimy wyłącznie powiązania z konkretnymi elementami projektu.
