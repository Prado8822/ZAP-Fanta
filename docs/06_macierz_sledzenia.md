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

### Cele biznesowe

Każdy wiersz wskazuje, od kogo pozyskać dane do pomiaru. Wartości bazowe i docelowe w [karcie projektu](01_karta_projektu.md#cel-01) są hipotezami. Z właścicielem wypożyczalni ([INT-01](01_karta_projektu.md#int-01)) trzeba uzgodnić dostępność danych oraz sposób porównania wyników.

| Miernik | Interesariusze i dane | Moduły | Co sprawdzić w wymaganiach |
|---|---|---|---|
| [CEL-01](01_karta_projektu.md#cel-01) Odsetek zamówień z prawem przyznanym w ciągu 60 s | Widz [INT-02](01_karta_projektu.md#int-02) czeka na dostęp. Operator [INT-05](01_karta_projektu.md#int-05) potwierdza zapłatę, a administrator [INT-04](01_karta_projektu.md#int-04) pomaga zestawić czasy zdarzeń. | [MOD-03](01_karta_projektu.md#mod-03), [MOD-04](01_karta_projektu.md#mod-04) | W [FR-03](02_wymagania.md#fr-03) powstaje zamówienie. W [FR-04](02_wymagania.md#fr-04) czas mierzymy od potwierdzenia zapłaty do przyznania prawa. Zamówienie uwzględniamy dopiero po potwierdzeniu zapłaty, nawet jeśli operator odrzucił wcześniejszą próbę. |
| [CEL-02](01_karta_projektu.md#cel-02) Zgłoszenia o terminie dostępu | Właściciel [INT-01](01_karta_projektu.md#int-01) zestawia zgłoszenia widzów [INT-02](01_karta_projektu.md#int-02) z liczbą wypożyczeń. Dostawca [INT-06](01_karta_projektu.md#int-06) pomaga wyjaśnić przerwy w seansie. | [MOD-03](01_karta_projektu.md#mod-03), [MOD-04](01_karta_projektu.md#mod-04), [MOD-05](01_karta_projektu.md#mod-05) | [FR-02](02_wymagania.md#fr-02) umożliwia dostęp do własnych zamówień. [FR-04](02_wymagania.md#fr-04) określa przyznanie prawa, a [FR-05](02_wymagania.md#fr-05) początek odliczania. Zgłoszenia liczymy poza systemem zgodnie z [OUT-04](01_karta_projektu.md#out-04). |
| [CEL-03](01_karta_projektu.md#cel-03) Oferty bez korekty ceny | Redakcja [INT-03](01_karta_projektu.md#int-03) wskazuje w dzienniku przyczynę zmiany ceny. | [MOD-06](01_karta_projektu.md#mod-06), [MOD-02](01_karta_projektu.md#mod-02), [MOD-03](01_karta_projektu.md#mod-03) | [FR-01](02_wymagania.md#fr-01) i [FR-03](02_wymagania.md#fr-03) pokazują cenę widzowi. Do pomiaru potrzebne są zapisy redakcji o publikacji i korektach. Wymaganie dotyczące publikacji oferty pozostaje do opisania. |

### Aktorzy i zakres dostępu

<a name="powiazania-aktorow"></a>W [macierzy uprawnień](02_wymagania.md#uprawnienia) każda kolumna odpowiada jednej roli. Poniżej rozróżniamy zachowania opisane w scenariuszach i przypadki, które wymagają jeszcze osobnego sprawdzenia.

| Interesariusz | Aktor | Powiązanie z wymaganiami i modułami | Granica dostępu do sprawdzenia |
|---|---|---|---|
| [INT-02](01_karta_projektu.md#int-02) | [ACT-01](02_wymagania.md#act-01) Gość | [FR-01](#wiersz-fr-01) obejmuje publiczne wyszukiwanie. W [GWT-06](02_wymagania.md#gwt-06) gość nie może złożyć zamówienia. | Gość nie odczyta listy ani szczegółów zamówienia, nawet gdy zna jego identyfikator. |
| [INT-02](01_karta_projektu.md#int-02) | [ACT-02](02_wymagania.md#act-02) Klient | [FR-02](#wiersz-fr-02) ogranicza listę do własnych zamówień. [FR-03](#wiersz-fr-03) przypisuje zamówienie do konta. [FR-04](#wiersz-fr-04) i [FR-05](#wiersz-fr-05) rozdzielają płatność i zgodę na odtworzenie. | W [GWT-03](02_wymagania.md#gwt-03) klient widzi tylko A. Trzeba jeszcze sprawdzić, czy system odrzuca próby odczytu, zapłaty i odtworzenia po podaniu identyfikatora cudzego zamówienia B. |
| [INT-03](01_karta_projektu.md#int-03) | [ACT-03](02_wymagania.md#act-03) Redaktor katalogu | Po zalogowaniu w [MOD-01](01_karta_projektu.md#mod-01) publikuje ofertę w [MOD-06](01_karta_projektu.md#mod-06). Oferta trafia do [MOD-02](01_karta_projektu.md#mod-02). | Redaktor może opublikować ofertę, ale nie może odczytać zamówień ani historii wypożyczeń klientów. Brakuje jeszcze scenariuszy publikacji. |
| [INT-04](01_karta_projektu.md#int-04) | Brak roli w aplikacji | Administrator diagnozuje opóźnienia opisane przy [CEL-01](01_karta_projektu.md#cel-01). | Dostęp do zapisów zdarzeń nie daje uprawnień klienta ani redaktora. |

### Założenia, ograniczenia i ryzyka

| Odniesienie do karty | Obszar | Co trzeba zweryfikować |
|---|---|---|
| [ZAL-01](01_karta_projektu.md#zal-01) | [FR-04](02_wymagania.md#fr-04), [FR-05](02_wymagania.md#fr-05) | Czy klient może odłożyć aktywację bez limitu? [Przykład 72 godzin](#granica-czasu) zakłada, że może poczekać do następnego dnia. |
| [ZAL-02](01_karta_projektu.md#zal-02) | [MOD-04](01_karta_projektu.md#mod-04), [INT-05](01_karta_projektu.md#int-05) | Jak powiązać opóźnione potwierdzenie z zamówieniem i sprawdzić wynik wcześniejszej próby płatności? |
| [ZAL-03](01_karta_projektu.md#zal-03) | [MOD-05](01_karta_projektu.md#mod-05), [INT-06](01_karta_projektu.md#int-06) | Jak dostawca przerywa seans, gdy upływa czas wypożyczenia? |
| [OGR-01](01_karta_projektu.md#ogr-01) | [OUT-05](01_karta_projektu.md#out-05) | Czy każdą z pięciu historii można zrealizować online w przeglądarce? |
| [OGR-02](01_karta_projektu.md#ogr-02) | [FR-01](02_wymagania.md#fr-01), [FR-03](02_wymagania.md#fr-03), [FR-04](02_wymagania.md#fr-04) | Czy oferta, zamówienie i płatność mają używać wyłącznie PLN? Kwoty w scenariuszach są przykładowe. |
| [R-01](01_karta_projektu.md#r-01) | Karta projektu, rozdz. 1.1–1.3 | Czy odpowiedzi zamawiającego uwzględniono we wszystkich powiązanych wymaganiach? |
| [R-02](01_karta_projektu.md#r-02) | Recenzje, rozdz. 1.4 | Czy uzgodniono czas pracy obu osób i termin recenzji? |
| [R-03](01_karta_projektu.md#r-03) | [ZAL-02](01_karta_projektu.md#zal-02), [ZAL-03](01_karta_projektu.md#zal-03) | Czy dokumentacja obu dostawców pozwala rozstrzygnąć przypadki opóźnienia i awarii? |
| [R-04](01_karta_projektu.md#r-04) | Dokument zbiorczy, w tym rozdz. 6 | Czy po eksporcie widać wszystkie kolumny tabel i podpisy diagramów? |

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

[Cele biznesowe](#cele-biznesowe) pokazują, do czego służą wyniki poszczególnych historii. Powiązania z modelami procesów, architekturą, API, danymi i sekwencjami uzupełnimy po ich opracowaniu.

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

| Miara | Stan po określeniu uprawnień |
|---|---|
| Aktorzy powiązani z interesariuszami i kolumnami macierzy uprawnień | 3 z 3 |
| Aktorzy z co najmniej jedną historią w rozdziale 2.3 | 2 z 3. Brakuje historii redaktora katalogu. |
| Mierniki powiązane z interesariuszami i modułami | 3 z 3. Wartości do potwierdzenia. |
| Moduły z opisanym wynikiem | 6 z 6 |
| Wyłączenia powiązane z co najmniej jednym modułem | 5 z 5 |
| Historie Must Have z przypisanym modułem i dwoma scenariuszami | 5 z 5, łącznie 10 scenariuszy |
| Wymagania Must Have z powiązaniem z architekturą, danymi lub sekwencją | 0 z 5. Rozdziały 3 i 4 pozostają do opracowania. |
| Pokrycie wymagań niefunkcjonalnych | Do oceny po opracowaniu rozdziału 2.4 i rozwiązań projektowych. |
| Elementy architektury i tabele ERD bez powiązania z wymaganiem | Do sprawdzenia po opracowaniu rozdziałów 3 i 4. |

Powiązania modułów z wyłączeniami opisują zakres MVP. Przy obliczaniu pokrycia wymagań uwzględnimy wyłącznie powiązania z konkretnymi elementami projektu.
