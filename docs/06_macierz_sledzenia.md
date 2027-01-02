# 6. Matryca Śledzenia Wymagań (Traceability Matrix)

<!--
Właściciel wiodący: QA / Tech Writer. Aktualizuje ją autor każdego PR zmieniającego wymagania lub elementy projektu.
Minimum: 100% FR "Must" i 100% NFR ma powiązanie z co najmniej jednym elementem architektury/danych/sekwencji.
Typowe błędy: macierz uzupełniana w ostatniej chwili i niezgodna z treścią; ID nieistniejące w rozdziałach;
"osierocone" wymagania (brak realizacji) lub "osierocone" elementy projektu (brak wymagania, które uzasadnia ich istnienie).
-->

## Granice MVP

Punktem wyjścia jest [karta projektu](01_karta_projektu.md). Każdy wiersz wskazuje wynik modułu i wyłączenia, które ograniczają jego zakres. OUT-01–OUT-05 mają priorytet [Won’t Have w tej wersji](02_wymagania.md#wylaczenia-wont). Odnośniki prowadzą do definicji w rozdziale 1.3.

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
| [CEL-02](01_karta_projektu.md#cel-02) Zgłoszenia o terminie dostępu | Właściciel [INT-01](01_karta_projektu.md#int-01) zestawia zgłoszenia widzów [INT-02](01_karta_projektu.md#int-02) z liczbą wypożyczeń. Dostawca [INT-06](01_karta_projektu.md#int-06) pomaga wyjaśnić przerwy w seansie. | [MOD-03](01_karta_projektu.md#mod-03), [MOD-04](01_karta_projektu.md#mod-04), [MOD-05](01_karta_projektu.md#mod-05) | [FR-02](02_wymagania.md#fr-02) umożliwia dostęp do własnych zamówień. [FR-04](02_wymagania.md#fr-04) określa przyznanie prawa, a [FR-05](02_wymagania.md#fr-05) początek odliczania. Termin wygaśnięcia określa [FR-08](02_wymagania.md#fr-08), a klient sprawdza go w [FR-09](02_wymagania.md#fr-09). Zgłoszenia liczymy poza systemem zgodnie z [OUT-04](01_karta_projektu.md#out-04). |
| [CEL-03](01_karta_projektu.md#cel-03) Oferty bez korekty ceny | Redakcja [INT-03](01_karta_projektu.md#int-03) powinna wskazać daty i przyczyny korekt. Dostępność tych danych wymaga potwierdzenia. [FR-14](#wiersz-fr-14) obejmuje tylko własne publikacje. | [MOD-06](01_karta_projektu.md#mod-06), [MOD-02](01_karta_projektu.md#mod-02), [MOD-03](01_karta_projektu.md#mod-03) | [FR-01](02_wymagania.md#fr-01) i [FR-03](02_wymagania.md#fr-03) pokazują cenę widzowi. Do pomiaru potrzebne są zapisy redakcji o publikacji i korektach. Punktem wyjścia do pomiaru jest publikacja oferty w [FR-07](02_wymagania.md#fr-07). |

### Aktorzy i zakres dostępu

<a name="powiazania-aktorow"></a>W [macierzy uprawnień](02_wymagania.md#uprawnienia) każda kolumna odpowiada jednej roli. Decyzje dla poszczególnych operacji opisuje [macierz RBAC](05_bezpieczenstwo_eksploatacja.md#rbac).

| Interesariusz | Aktor | Powiązanie z wymaganiami i modułami | Granica dostępu do sprawdzenia |
|---|---|---|---|
| [INT-02](01_karta_projektu.md#int-02) | [ACT-01](02_wymagania.md#act-01) Gość | [FR-01](#wiersz-fr-01) obejmuje publiczne wyszukiwanie. [FR-06](#wiersz-fr-06) pozwala założyć konto klienta. W [GWT-06](02_wymagania.md#gwt-06) gość nie może złożyć zamówienia. | Odmowę odczytu zamówienia opisuje [GWT-27](02_wymagania.md#gwt-27), a próbę uzyskania uprawnień redaktora [GWT-24](02_wymagania.md#gwt-24). |
| [INT-02](01_karta_projektu.md#int-02) | [ACT-02](02_wymagania.md#act-02) Klient | [FR-02](#wiersz-fr-02) ogranicza listę do własnych zamówień. [FR-03](#wiersz-fr-03) przypisuje zamówienie do konta. [FR-04](#wiersz-fr-04) i [FR-05](#wiersz-fr-05) rozdzielają płatność i zgodę na odtworzenie. | W [GWT-03](02_wymagania.md#gwt-03) klient widzi tylko A. [FR-08](#wiersz-fr-08) ogranicza czas dostępu. W [FR-09](#wiersz-fr-09) klient widzi własną historię. Próba odczytu cudzego B kończy się odmową ([GWT-18](02_wymagania.md#gwt-18)). |
| [INT-03](01_karta_projektu.md#int-03) | [ACT-03](02_wymagania.md#act-03) Redaktor katalogu | Po zalogowaniu w [MOD-01](01_karta_projektu.md#mod-01) publikuje ofertę w [MOD-06](01_karta_projektu.md#mod-06). Oferta trafia do [MOD-02](01_karta_projektu.md#mod-02). | Redaktor może opublikować ofertę, ale nie może odczytać zamówień ani historii wypożyczeń klientów. Publikację opisuje [FR-07](#wiersz-fr-07), a odmowę odczytu historii [GWT-28](02_wymagania.md#gwt-28). |
| [INT-04](01_karta_projektu.md#int-04) | Brak roli w aplikacji | Administrator diagnozuje opóźnienia opisane przy [CEL-01](01_karta_projektu.md#cel-01). | Dostęp do zapisów zdarzeń nie daje uprawnień klienta ani redaktora. |

### Założenia, ograniczenia i ryzyka

| Odniesienie do karty | Obszar | Co trzeba zweryfikować |
|---|---|---|
| [ZAL-01](01_karta_projektu.md#zal-01) | [FR-04](02_wymagania.md#fr-04), [FR-05](02_wymagania.md#fr-05) | Czy klient może odłożyć aktywację bez limitu? [Przykład 72 godzin](#granica-czasu) zakłada, że może poczekać do następnego dnia. |
| [ZAL-02](01_karta_projektu.md#zal-02) | [MOD-04](01_karta_projektu.md#mod-04), [INT-05](01_karta_projektu.md#int-05) | Jak powiązać opóźnione potwierdzenie z zamówieniem i sprawdzić wynik wcześniejszej próby płatności? |
| [ZAL-03](01_karta_projektu.md#zal-03) | [MOD-05](01_karta_projektu.md#mod-05), [INT-06](01_karta_projektu.md#int-06) | Jak dostawca przerywa seans, gdy upływa czas wypożyczenia? |
| [OGR-01](01_karta_projektu.md#ogr-01) | [OUT-05](01_karta_projektu.md#out-05) | Czy każdą z 15 historii można zrealizować online w przeglądarce? |
| [OGR-02](01_karta_projektu.md#ogr-02) | [FR-01](02_wymagania.md#fr-01), [FR-03](02_wymagania.md#fr-03), [FR-04](02_wymagania.md#fr-04) | Czy oferta, zamówienie i płatność mają używać wyłącznie PLN? Kwoty w scenariuszach są przykładowe. |
| [R-01](01_karta_projektu.md#r-01) | Karta projektu, rozdz. 1.1–1.3 | Czy odpowiedzi zamawiającego uwzględniono we wszystkich powiązanych wymaganiach? |
| [R-02](01_karta_projektu.md#r-02) | Recenzje, rozdz. 1.4 | Czy uzgodniono czas pracy obu osób i termin recenzji? |
| [R-03](01_karta_projektu.md#r-03) | [ZAL-02](01_karta_projektu.md#zal-02), [ZAL-03](01_karta_projektu.md#zal-03) | Czy dokumentacja obu dostawców pozwala rozstrzygnąć przypadki opóźnienia i awarii? |
| [R-04](01_karta_projektu.md#r-04) | Dokument zbiorczy, w tym rozdz. 6 | Czy po eksporcie widać wszystkie kolumny tabel i podpisy diagramów? |

### Przykład kontroli granicy 72 godzin

<a name="granica-czasu"></a>Wszystkie godziny podano w UTC. W przykładzie zakładamy, że klient może odłożyć pierwszy seans do następnego dnia.

1. W poniedziałek o 18:00 operator potwierdza zapłatę ([MOD-04](01_karta_projektu.md#mod-04)). Odliczanie jeszcze się nie zaczyna.
2. We wtorek o 19:55 system odmawia dostępu. Dopiero o 20:00 po raz pierwszy zezwala na odtworzenie ([GWT-09](02_wymagania.md#gwt-09)). Od tej chwili biegną 72 godziny.
3. Wznowienie seansu w czwartek nie przesuwa terminu widocznego w historii ([MOD-03](01_karta_projektu.md#mod-03)).
4. W piątek o 19:59:59 UTC można jeszcze wznowić seans na sekundę ([GWT-15](02_wymagania.md#gwt-15)). O 20:00:00 UTC dostęp wygasa. System odmawia wznowienia ([GWT-16](02_wymagania.md#gwt-16)) i kończy dostęp także podczas seansu ([GWT-26](02_wymagania.md#gwt-26)).

## 6.1. Wymagania funkcjonalne

Każdy identyfikator FR prowadzi do kryteriów akceptacji w rozdziale 2.3. Każda historia Must Have ma parę scenariuszy i co najmniej jeden [dodatkowy przypadek graniczny](#zrodla-fr). Historie Should Have i Could Have mają po jednym scenariuszu oraz [ocenę INVEST](02_wymagania.md#invest-fr-10-15).

[Powiązania z API i danymi](#powiazania-dane-api) pokazują, które operacje realizują każdą historię Must Have.

W kolumnie „Cel” wskazujemy także powiązania pośrednie. Rejestracja i logowanie prowadzą do własnej historii klienta (CEL-02). Filtr i sortowanie pomagają znaleźć opublikowaną ofertę z ceną, a funkcje redakcji dotyczą jej przygotowania lub utrzymania (CEL-03). Wpływ na wartości mierników oceniamy według [metody z karty projektu](01_karta_projektu.md#cel-01).

| Wymaganie | Moduł | Cel | Proces | Priorytet | Wynik do sprawdzenia | Scenariusze |
|---|---|---|---|---|---|---|
| <a name="wiersz-fr-01"></a>[FR-01](02_wymagania.md#fr-01) Wyszukanie filmu | [MOD-02](01_karta_projektu.md#mod-02) | [CEL-03](01_karta_projektu.md#cel-03) | [PROC-01](#powiazania-proc-01) | Must Have | Oferta i cena albo informacja o braku wyników. | [GWT-01](02_wymagania.md#gwt-01), [GWT-02](02_wymagania.md#gwt-02) |
| <a name="wiersz-fr-02"></a>[FR-02](02_wymagania.md#fr-02) Logowanie | [MOD-01](01_karta_projektu.md#mod-01) | [CEL-02](01_karta_projektu.md#cel-02), [CEL-03](01_karta_projektu.md#cel-03) | [PROC-01](#powiazania-proc-01), [PROC-03](#powiazania-proc-03) | Must Have | Klient widzi własne zamówienia po udanym logowaniu. Redaktor uzyskuje dostęp do publikacji. [ADR-003](#adr-003) opisuje także wylogowanie. | [GWT-03](02_wymagania.md#gwt-03), [GWT-04](02_wymagania.md#gwt-04) |
| <a name="wiersz-fr-03"></a>[FR-03](02_wymagania.md#fr-03) Złożenie zamówienia | [MOD-03](01_karta_projektu.md#mod-03) | [CEL-01](01_karta_projektu.md#cel-01), [CEL-03](01_karta_projektu.md#cel-03) | [PROC-01](#powiazania-proc-01) | Must Have | Zamówienie jednego filmu z kwotą do zapłaty albo odmowa złożenia zamówienia. | [GWT-05](02_wymagania.md#gwt-05), [GWT-06](02_wymagania.md#gwt-06) |
| <a name="wiersz-fr-04"></a>[FR-04](02_wymagania.md#fr-04) Płatność za zamówienie | [MOD-04](01_karta_projektu.md#mod-04) | [CEL-01](01_karta_projektu.md#cel-01), [CEL-02](01_karta_projektu.md#cel-02) | [PROC-01](#powiazania-proc-01) | Must Have | Tylko potwierdzona zapłata daje prawo do uruchomienia filmu. Ani potwierdzenie, ani odrzucenie płatności nie rozpoczyna odliczania. | [GWT-07](02_wymagania.md#gwt-07), [GWT-08](02_wymagania.md#gwt-08) |
| <a name="wiersz-fr-05"></a>[FR-05](02_wymagania.md#fr-05) Pierwsze odtworzenie filmu | [MOD-05](01_karta_projektu.md#mod-05) | [CEL-02](01_karta_projektu.md#cel-02) | [PROC-02](#powiazania-proc-02) | Must Have | Pierwsza zgoda wyznacza termin wygaśnięcia po 72 godzinach. Odmowa nie uruchamia odliczania, a kolejna zgoda nie przesuwa terminu. | [GWT-09](02_wymagania.md#gwt-09), [GWT-10](02_wymagania.md#gwt-10) |
| <a name="wiersz-fr-06"></a>[FR-06](02_wymagania.md#fr-06) Rejestracja konta klienta | [MOD-01](01_karta_projektu.md#mod-01) | [CEL-02](01_karta_projektu.md#cel-02) | [PROC-01](#powiazania-proc-01) | Must Have | Powstaje jedno konto klienta. Próba ponownej rejestracji z tym samym identyfikatorem nie daje dostępu do istniejącego konta. Zasady nadawania roli opisuje [ADR-003](#adr-003). | [GWT-11](02_wymagania.md#gwt-11), [GWT-12](02_wymagania.md#gwt-12) |
| <a name="wiersz-fr-07"></a>[FR-07](02_wymagania.md#fr-07) Publikacja oferty filmu | [MOD-06](01_karta_projektu.md#mod-06) | [CEL-03](01_karta_projektu.md#cel-03) | [PROC-03](#powiazania-proc-03) | Must Have | Oferta z opisem i ceną jest dostępna po publikacji przez redaktora. Próba publikacji przez klienta kończy się odmową. | [GWT-13](02_wymagania.md#gwt-13), [GWT-14](02_wymagania.md#gwt-14) |
| <a name="wiersz-fr-08"></a>[FR-08](02_wymagania.md#fr-08) Wygaśnięcie dostępu do filmu | [MOD-05](01_karta_projektu.md#mod-05) | [CEL-02](01_karta_projektu.md#cel-02) | [PROC-02](#powiazania-proc-02) | Must Have | Wznowienie sekundę przed terminem nie wydłuża wypożyczenia. Dokładnie po 72 godzinach dostęp wygasa. | [GWT-15](02_wymagania.md#gwt-15), [GWT-16](02_wymagania.md#gwt-16) |
| <a name="wiersz-fr-09"></a>[FR-09](02_wymagania.md#fr-09) Historia wypożyczeń i stan zamówienia | [MOD-03](01_karta_projektu.md#mod-03) | [CEL-01](01_karta_projektu.md#cel-01), [CEL-02](01_karta_projektu.md#cel-02) | [PROC-01](#powiazania-proc-01), [PROC-02](#powiazania-proc-02) | Must Have | Klient widzi własne zamówienia, wynik płatności i pozostały czas. Nie może odczytać cudzego zamówienia po identyfikatorze. | [GWT-17](02_wymagania.md#gwt-17), [GWT-18](02_wymagania.md#gwt-18) |
| <a name="wiersz-fr-10"></a>[FR-10](02_wymagania.md#fr-10) Przedterminowe wycofanie oferty | [MOD-06](01_karta_projektu.md#mod-06) | [CEL-03](01_karta_projektu.md#cel-03) | [PROC-03](#powiazania-proc-03) | Should Have | Po wycofaniu oferta znika z wyników i nie można złożyć na nią nowego zamówienia. | [GWT-33](02_wymagania.md#gwt-33) |
| <a name="wiersz-fr-11"></a>[FR-11](02_wymagania.md#fr-11) Filtrowanie katalogu według gatunku | [MOD-02](01_karta_projektu.md#mod-02) | [CEL-03](01_karta_projektu.md#cel-03) | [PROC-01](#powiazania-proc-01) | Should Have | Wyniki zawierają tylko opublikowane oferty z wybranego gatunku. | [GWT-34](02_wymagania.md#gwt-34) |
| <a name="wiersz-fr-12"></a>[FR-12](02_wymagania.md#fr-12) Korekta opisu opublikowanej oferty | [MOD-06](01_karta_projektu.md#mod-06) | [CEL-03](01_karta_projektu.md#cel-03) | [PROC-03](#powiazania-proc-03) | Should Have | Katalog pokazuje poprawiony opis, a cena i stan zamówień pozostają bez zmian. | [GWT-35](02_wymagania.md#gwt-35) |
| <a name="wiersz-fr-13"></a>[FR-13](02_wymagania.md#fr-13) Sortowanie wyników według tytułu | [MOD-02](01_karta_projektu.md#mod-02) | [CEL-03](01_karta_projektu.md#cel-03) | [PROC-01](#powiazania-proc-01) | Could Have | Sortowanie zmienia kolejność wyników bez zmiany zestawu ofert i cen. | [GWT-36](02_wymagania.md#gwt-36) |
| <a name="wiersz-fr-14"></a>[FR-14](02_wymagania.md#fr-14) Dziennik działań redaktora | [MOD-06](01_karta_projektu.md#mod-06) | [CEL-03](01_karta_projektu.md#cel-03) | [PROC-03](#powiazania-proc-03) | Could Have | Redaktor widzi w dzienniku własne wpisy publikacji z ofertą, rodzajem działania i czasem. | [GWT-37](02_wymagania.md#gwt-37) |
| <a name="wiersz-fr-15"></a>[FR-15](02_wymagania.md#fr-15) Podgląd oferty przed publikacją | [MOD-06](01_karta_projektu.md#mod-06) | [CEL-03](01_karta_projektu.md#cel-03) | [PROC-03](#powiazania-proc-03) | Could Have | Podgląd pokazuje dane z formularza i nie powoduje publikacji. | [GWT-38](02_wymagania.md#gwt-38) |

[Zestawienie historii](02_wymagania.md#zestawienie) wskazuje aktorów i interesariuszy. [Powiązania ze szkicem architektury](#powiazania-architektury) wskazują odpowiedzialne kontenery i integracje. [Powiązania danych i API](#powiazania-dane-api) rozwijają zamówienie, płatność i historię klienta.

<a name="powiazania-ui"></a>

### Makiety klienta

| Ekran i wymagania | Przebieg | Co sprawdzić |
|---|---|---|
| [UI-01 · Oferta](zalaczniki/README.md#ui-01) · [FR-03](#wiersz-fr-03) | [PROC-01](#powiazania-proc-01) · [SEQ-01](04_dane_i_logika.md#seq-01) · [API-03](04_dane_i_logika.md#api-03) | [GWT-05](02_wymagania.md#gwt-05). Cena na karcie, przycisku i w podsumowaniu wynosi 12,00 zł. Zamówienie czeka na płatność. |
| [UI-02 · Historia](zalaczniki/README.md#ui-02) · [FR-09](#wiersz-fr-09) | [PROC-01](#powiazania-proc-01) · [SEQ-01](04_dane_i_logika.md#seq-01) · [API-09](04_dane_i_logika.md#api-09) | [GWT-17](02_wymagania.md#gwt-17). Widać A, C i D, bez cudzego B. Przy C brak dostępu. Odróżnić pustą listę od błędu odczytu. |
| [UI-02 · Odtwarzanie](zalaczniki/ui-02-wypozyczenia.svg) · [FR-05](#wiersz-fr-05), [FR-08](#wiersz-fr-08), [FR-09](#wiersz-fr-09) | [PROC-02](#powiazania-proc-02) · [SEQ-02](04_dane_i_logika.md#seq-02) · [API-05](04_dane_i_logika.md#api-05) · [ST-01](04_dane_i_logika.md#st-01) | Przy D brak licznika do [pierwszej zgody](02_wymagania.md#gwt-09). Przy A porównać termin przed wznowieniem i po nim. Na [granicy 72 godzin](#granica-czasu) znika „Wznów” i obowiązuje [odmowa](02_wymagania.md#gwt-16). |

Dla [NFR-07](#wiersz-nfr-07) na UI-02 o 18:00 UTC pozostały 2 godziny do 20:00 UTC (7200 sekund). To wartość oczekiwana w [planowanej próbie](02_wymagania.md#pomiar-07). Sam przegląd makiety nie mierzy czasu odpowiedzi użytkownika.

### PROC-01. Zamówienie i płatność

<a name="powiazania-proc-01"></a>[Diagram PROC-01](02_wymagania.md#proc-01) obejmuje sześć historii Must Have. Przy wyborze oferty klient lub gość może też użyć filtra ([FR-11](#wiersz-fr-11), [GWT-34](02_wymagania.md#gwt-34)) i sortowania ([FR-13](#wiersz-fr-13), [GWT-36](02_wymagania.md#gwt-36)). Stan zamówienia w historii może sprawdzić tylko jego właściciel ([GWT-17](02_wymagania.md#gwt-17), [GWT-18](02_wymagania.md#gwt-18)).

| Etap lub wynik | Wymagania | Stan zamówienia i prawo do filmu | Podstawa weryfikacji |
|---|---|---|---|
| Wybór oferty i dostęp do konta | [FR-01](#wiersz-fr-01), [FR-06](#wiersz-fr-06), [FR-02](#wiersz-fr-02) | Wyszukanie filmu, rejestracja i logowanie nie tworzą zamówienia. Gość nie może go złożyć. | [GWT-01](02_wymagania.md#gwt-01), [GWT-11](02_wymagania.md#gwt-11), [GWT-03](02_wymagania.md#gwt-03), [GWT-06](02_wymagania.md#gwt-06) |
| Decyzja klienta | [FR-03](#wiersz-fr-03) | Rezygnacja przed potwierdzeniem oznacza brak zamówienia. Po potwierdzeniu powstaje jedno nieopłacone zamówienie bez prawa do filmu. | [GWT-05](02_wymagania.md#gwt-05). Zachowanie ceny z chwili złożenia zamówienia to propozycja [RB-01](02_wymagania.md#rb-01) z [GWT-21](02_wymagania.md#gwt-21). |
| Zlecenie płatności | [FR-04](#wiersz-fr-04) | Tylko właściciel może zlecić płatność. Próba zapłaty za cudze zamówienie nie trafia do operatora i nie zmienia stanu zamówienia. | [GWT-31](02_wymagania.md#gwt-31) |
| Potwierdzenie zapłaty | [FR-04](#wiersz-fr-04), [FR-09](#wiersz-fr-09) | Zamówienie opłacone. Klient ma prawo do filmu, ale nie ma jeszcze terminu wygaśnięcia. | [GWT-07](02_wymagania.md#gwt-07), [GWT-17](02_wymagania.md#gwt-17), [RB-03](02_wymagania.md#rb-03) i [przykład 72 godzin](#granica-czasu) |
| Odrzucenie płatności | [FR-04](#wiersz-fr-04), [FR-09](#wiersz-fr-09) | Zamówienie nieopłacone. W historii widać odrzucenie. Brak prawa do filmu. | [GWT-08](02_wymagania.md#gwt-08), [GWT-17](02_wymagania.md#gwt-17) |
| Brak odpowiedzi operatora | [FR-04](#wiersz-fr-04), [FR-09](#wiersz-fr-09) | Zamówienie bez potwierdzenia zapłaty. Wynik nieznany, brak prawa do filmu. Sam powrót z bramki nie rozstrzyga wyniku. | [RB-02](02_wymagania.md#rb-02), [ZAL-02](01_karta_projektu.md#zal-02). Proponowaną [kontrolę po awarii](#kontrola-platnosci) i warunki ponowienia trzeba uzgodnić z operatorem. |

### PROC-02. Uruchomienie i zakończenie seansu

<a name="powiazania-proc-02"></a>[Diagram PROC-02](02_wymagania.md#proc-02) łączy decyzję o odtworzeniu w [MOD-05](01_karta_projektu.md#mod-05) z terminem widocznym w historii wypożyczeń ([MOD-03](01_karta_projektu.md#mod-03)). [Przykład 72 godzin](#granica-czasu) pozwala prześledzić jedno wypożyczenie od zapłaty do wygaśnięcia.

| Przebieg | Wymagania | Termin i miejsce na seans | Podstawa weryfikacji |
|---|---|---|---|
| Brak potwierdzenia zapłaty lub cudze wypożyczenie | [FR-05](#wiersz-fr-05) | System odmawia. Nie zajmuje miejsca ani nie zmienia terminu właściciela. | [GWT-10](02_wymagania.md#gwt-10), [GWT-32](02_wymagania.md#gwt-32) |
| Brak wolnego miejsca | [FR-05](#wiersz-fr-05) | Klient zachowuje prawo do filmu. Przed pierwszą zgodą odliczanie się nie zaczyna. Odmowa wznowienia nie zatrzymuje odliczania. Liczba zajętych miejsc się nie zmienia. | Propozycja [RB-05](02_wymagania.md#rb-05), [GWT-30](02_wymagania.md#gwt-30) |
| Pierwsza zgoda | [FR-05](#wiersz-fr-05), [FR-09](#wiersz-fr-09) | Seans zajmuje jedno miejsce. W historii klient widzi, że dostęp wygaśnie dokładnie 72 godziny po pierwszej zgodzie. | [RB-03](02_wymagania.md#rb-03), [GWT-09](02_wymagania.md#gwt-09), [GWT-17](02_wymagania.md#gwt-17). Według propozycji z [GWT-23](02_wymagania.md#gwt-23) tylko jedno z dwóch równoczesnych żądań zajmuje ostatnie miejsce. |
| Klient kończy seans i później wznawia film | [FR-08](#wiersz-fr-08), [FR-09](#wiersz-fr-09) | Koniec seansu zwalnia miejsce. Wznowienie wymaga wolnego miejsca. Przy wznowieniu sekundę przed wygaśnięciem system zezwala na odtwarzanie przez jedną sekundę. | [RB-04](02_wymagania.md#rb-04), [RB-05](02_wymagania.md#rb-05), [GWT-15](02_wymagania.md#gwt-15) |
| Dokładnie 72 godziny od pierwszej zgody | [FR-08](#wiersz-fr-08) | Nowa próba kończy się odmową. Trwający seans kończy się i zwalnia miejsce. | [GWT-16](02_wymagania.md#gwt-16), [GWT-26](02_wymagania.md#gwt-26), do potwierdzenia z dostawcą [ZAL-03](01_karta_projektu.md#zal-03) |
| Zerwanie połączenia | [FR-08](#wiersz-fr-08), [FR-09](#wiersz-fr-09) | Termin w historii pozostaje bez zmian. Trzeba uzgodnić, kiedy zwolnić miejsce i jak rozpoznać powrót do seansu. | [RB-05](02_wymagania.md#rb-05) i [pytania w PROC-02](02_wymagania.md#proc-02) |

### PROC-03. Publikacja oferty

<a name="powiazania-proc-03"></a>[Diagram PROC-03](02_wymagania.md#proc-03) pokazuje podstawową publikację i funkcje opcjonalne w [MOD-06](01_karta_projektu.md#mod-06). Publikacja udostępnia ofertę w [MOD-02](01_karta_projektu.md#mod-02).

| Przebieg | Wymaganie i priorytet | Wynik do sprawdzenia | Podstawa weryfikacji |
|---|---|---|---|
| Logowanie redaktora | [FR-02](#wiersz-fr-02) · Must Have | System udostępnia publikację po zalogowaniu na konto z uprawnieniami redaktora. | [GWT-20](02_wymagania.md#gwt-20), [macierz uprawnień](02_wymagania.md#uprawnienia) |
| Publikacja dla nowego lub istniejącego filmu | [FR-07](#wiersz-fr-07) · Must Have | Po poprawnej próbie katalog pokazuje ofertę wybranego filmu z opisem i ceną. Żadna funkcja Should Have ani Could Have nie jest wymagana. | [GWT-13](02_wymagania.md#gwt-13) obejmuje udaną publikację. Model rozróżnia wybór filmu i wprowadzenie danych nowego filmu. |
| Odmowa lub konflikt | [FR-07](#wiersz-fr-07) · Must Have | Brak uprawnień, brak lub błąd ceny oraz wykryty konflikt blokują publikację. Dotychczasowa publiczna oferta pozostaje bez zmian. | [GWT-14](02_wymagania.md#gwt-14), [GWT-25](02_wymagania.md#gwt-25). Trzeba uzgodnić reguły walidacji ceny i wykrywania duplikatów. |
| Podgląd przed publikacją | [FR-15](#wiersz-fr-15) · Could Have | Redaktor może sprawdzić tytuł, opis i cenę przed wysłaniem. Oferta pozostaje poza katalogiem do publikacji. | [GWT-38](02_wymagania.md#gwt-38) |
| Korekta opisu | [FR-12](#wiersz-fr-12) · Should Have | Zmienia się opis, a cena i stan wcześniejszych zamówień i wypożyczeń pozostają bez zmian. | [GWT-35](02_wymagania.md#gwt-35). Zachowanie kwoty zamówienia po zmianie ceny to odrębna propozycja [RB-01](02_wymagania.md#rb-01). |
| Wycofanie oferty | [FR-10](#wiersz-fr-10) · Should Have | Wycofana oferta przestaje być dostępna dla nowych zamówień. Skutki dla opłaconych wypożyczeń są otwarte. | [GWT-33](02_wymagania.md#gwt-33), [RB-06](02_wymagania.md#rb-06) |
| Dziennik udanych publikacji | [FR-14](#wiersz-fr-14) · Could Have | Redaktor może wyświetlić własne wpisy o publikacjach. Dziennik pozostaje funkcją opcjonalną. | [GWT-37](02_wymagania.md#gwt-37) |

### Funkcje dodatkowe i granice uprawnień

| Historie | Aktor i źródło potrzeby | Warunek w zakresie Must Have | Wpływ na zakres Must Have |
|---|---|---|---|
| [FR-11](#wiersz-fr-11), [FR-13](#wiersz-fr-13) | [ACT-01](02_wymagania.md#act-01) Gość · [INT-02](01_karta_projektu.md#int-02) Widzowie | [FR-01](#wiersz-fr-01) dostarcza wyniki wyszukiwania. | Bez filtra i sortowania gość nadal może znaleźć ofertę po tytule. |
| [FR-10](#wiersz-fr-10), [FR-12](#wiersz-fr-12) | [ACT-03](02_wymagania.md#act-03) Redaktor katalogu · [INT-03](01_karta_projektu.md#int-03) Redakcja katalogu | [FR-07](#wiersz-fr-07) udostępnia opublikowaną ofertę. | Wycofanie dotyczy nowych zamówień, a korekta dotyczy opisu. Skutki wycofania dla opłaconych wypożyczeń są otwarte w [RB-06](02_wymagania.md#rb-06). |
| [FR-14](#wiersz-fr-14), [FR-15](#wiersz-fr-15) | [ACT-03](02_wymagania.md#act-03) Redaktor katalogu · [INT-03](01_karta_projektu.md#int-03) Redakcja katalogu | [FR-07](#wiersz-fr-07) dostarcza dane oferty do podglądu i zdarzenie publikacji do dziennika. | Publikacja działa samodzielnie. Podgląd nie publikuje oferty, a dziennik nie obejmuje danych klientów. |

### Źródła i przypadki graniczne

<a name="zrodla-fr"></a>Źródłem potrzeb są opisy interesariuszy w karcie projektu. Status każdej reguły podano w rozdziale 2.3. Warianty proponowane przez zespół służą do uzgodnień z zamawiającym.

| Wymaganie i przypadek | Źródło potrzeby | Reguły lub uprawnienia | Dodatkowe scenariusze | Co sprawdzić |
|---|---|---|---|---|
| [FR-01](#wiersz-fr-01) · Widoczność oferty | [INT-02](01_karta_projektu.md#int-02) | [RB-01](02_wymagania.md#rb-01) | [GWT-19](02_wymagania.md#gwt-19) | Tylko opublikowana oferta pojawia się w wynikach. |
| [FR-02](#wiersz-fr-02) · Zakres po zalogowaniu | [INT-02](01_karta_projektu.md#int-02), [INT-03](01_karta_projektu.md#int-03) | [Uprawnienia](02_wymagania.md#uprawnienia) | [GWT-20](02_wymagania.md#gwt-20) | Rolę redaktora potwierdzają uprawnienia konta. Błędne dane pozostawiają użytkownika z dostępem gościa. |
| [FR-03](#wiersz-fr-03) · Zmiana ceny | [INT-02](01_karta_projektu.md#int-02) | [RB-01](02_wymagania.md#rb-01) | [GWT-21](02_wymagania.md#gwt-21) | Do uzgodnienia, czy kwota już złożonego zamówienia jest stała. |
| [FR-04](#wiersz-fr-04) · Ponowne potwierdzenie | [INT-02](01_karta_projektu.md#int-02), [INT-05](01_karta_projektu.md#int-05) | [RB-02](02_wymagania.md#rb-02), [RB-03](02_wymagania.md#rb-03) | [GWT-22](02_wymagania.md#gwt-22), [GWT-31](02_wymagania.md#gwt-31) | Płatność może zlecić tylko właściciel. Sposób wykrywania powtórzeń wymaga uzgodnienia. |
| [FR-05](#wiersz-fr-05) · Równoczesne żądania | [INT-02](01_karta_projektu.md#int-02) | [RB-02](02_wymagania.md#rb-02), [RB-03](02_wymagania.md#rb-03), [RB-04](02_wymagania.md#rb-04), [RB-05](02_wymagania.md#rb-05) | [GWT-23](02_wymagania.md#gwt-23), [GWT-30](02_wymagania.md#gwt-30), [GWT-32](02_wymagania.md#gwt-32) | Tylko właściciel może aktywować wypożyczenie. Pierwsza zgoda wyznacza jeden termin. Limit dwóch seansów to propozycja. |
| [FR-06](#wiersz-fr-06) · Zakres rejestracji | [INT-02](01_karta_projektu.md#int-02) | [Uprawnienia](02_wymagania.md#uprawnienia) | [GWT-24](02_wymagania.md#gwt-24) | Rejestracja klienta nie daje uprawnień redaktora. |
| [FR-07](#wiersz-fr-07) · Niepełna oferta | [INT-03](01_karta_projektu.md#int-03) | [RB-01](02_wymagania.md#rb-01) | [GWT-25](02_wymagania.md#gwt-25) | Oferta bez ceny nie trafia do publicznego katalogu. |
| [FR-08](#wiersz-fr-08) · Koniec trwającego seansu | [INT-02](01_karta_projektu.md#int-02), [INT-06](01_karta_projektu.md#int-06) | [RB-03](02_wymagania.md#rb-03), [RB-04](02_wymagania.md#rb-04), [RB-05](02_wymagania.md#rb-05) | [GWT-26](02_wymagania.md#gwt-26) | Sprawdzić u dostawcy przerwanie dostępu dla aktywnego seansu i odmowę przedłużenia po terminie. |
| [FR-09](#wiersz-fr-09) · Prywatność i trwałość historii | [INT-02](01_karta_projektu.md#int-02) | [RB-02](02_wymagania.md#rb-02), [RB-03](02_wymagania.md#rb-03), [RB-04](02_wymagania.md#rb-04), [RB-06](02_wymagania.md#rb-06) | [GWT-27](02_wymagania.md#gwt-27), [GWT-28](02_wymagania.md#gwt-28), [GWT-29](02_wymagania.md#gwt-29) | Gość i redaktor nie widzą zamówień klienta. Zachowanie praw po wycofaniu oferty wymaga uzgodnienia. |

[Pytania do zamawiającego](01_karta_projektu.md#pytania) obejmują warunki płatności, pierwszego seansu i publikacji. [Reguły biznesowe](02_wymagania.md#rb-01) wskazują, które warianty przyjęto wyłącznie do sprawdzenia w scenariuszach.

## 6.2. Wymagania niefunkcjonalne

<a name="powiazania-nfr"></a>Każdy wiersz prowadzi do progu w rozdziale 2.4 i do procedury pomiaru. Mechanizmy są propozycjami do sprawdzenia przy projektowaniu. Numery rozdziałów wskazują, gdzie trzeba opisać rozwiązanie. Powiązanie z modułem nie wystarcza do potwierdzenia pokrycia przez architekturę.

| Wymaganie i proces | Cel i moduły | Proponowany mechanizm i miejsce opisu | Scenariusz weryfikacji |
|---|---|---|---|
| <a name="wiersz-nfr-01"></a>[NFR-01](02_wymagania.md#nfr-01) Wyszukiwanie<br/>[PROC-01](#powiazania-proc-01) | [CEL-03](01_karta_projektu.md#cel-03) · [MOD-02](01_karta_projektu.md#mod-02) | Indeks tytułów i odczyt ceny opublikowanej oferty (§4.1). [Obciążenie w DR-01 i DR-02](#kontrola-dr). | [Pomiar p95](02_wymagania.md#pomiar-01) dla [FR-01](#wiersz-fr-01) na podstawie [GWT-01](02_wymagania.md#gwt-01) i [GWT-02](02_wymagania.md#gwt-02). |
| <a name="wiersz-nfr-02"></a>[NFR-02](02_wymagania.md#nfr-02) Decyzja<br/>[PROC-02](#powiazania-proc-02) | [CEL-02](01_karta_projektu.md#cel-02) · [MOD-05](01_karta_projektu.md#mod-05) | Sprawdzenie prawa i zapis pierwszej zgody w krótkiej transakcji (§4.2). [Decyzje w DR-01 i DR-02](#kontrola-dr). | [Pomiar p95](02_wymagania.md#pomiar-02) dla [FR-05](#wiersz-fr-05) i [FR-08](#wiersz-fr-08). Zgoda w [GWT-09](02_wymagania.md#gwt-09), odmowa w [GWT-16](02_wymagania.md#gwt-16). |
| <a name="wiersz-nfr-03"></a>[NFR-03](02_wymagania.md#nfr-03) Dostępność<br/>[PROC-01](#powiazania-proc-01) | [CEL-01](01_karta_projektu.md#cel-01) · [MOD-03](01_karta_projektu.md#mod-03), [MOD-04](01_karta_projektu.md#mod-04) | [Sonda i rejestr minut niedostępności](05_bezpieczenstwo_eksploatacja.md#monitoring). [Wpływ obu awarii](#kontrola-dr). | [Raport miesięczny](02_wymagania.md#pomiar-03) z odczytu [FR-09](#wiersz-fr-09) po [FR-04](#wiersz-fr-04). Stan D z [GWT-17](02_wymagania.md#gwt-17), bez uruchamiania filmu. |
| <a name="wiersz-nfr-04"></a>[NFR-04](02_wymagania.md#nfr-04) Odtworzenie<br/>[PROC-01](#powiazania-proc-01), [PROC-02](#powiazania-proc-02) | [CEL-01](01_karta_projektu.md#cel-01), [CEL-02](01_karta_projektu.md#cel-02) · [MOD-03](01_karta_projektu.md#mod-03), [MOD-04](01_karta_projektu.md#mod-04), [MOD-05](01_karta_projektu.md#mod-05) | [Kopia bazowa i ciągły WAL](05_bezpieczenstwo_eksploatacja.md#kopie). [Pomiar w DR-01 i zależność od DR-02](#kontrola-dr). | [Próba RTO i RPO](02_wymagania.md#pomiar-04). Porównać prawo po [GWT-07](02_wymagania.md#gwt-07), brak prawa po [GWT-08](02_wymagania.md#gwt-08) i pierwotny termin z [GWT-09](02_wymagania.md#gwt-09) z zapisami sprzed awarii. |
| <a name="wiersz-nfr-05"></a>[NFR-05](02_wymagania.md#nfr-05) Poufność<br/>[PROC-01](#powiazania-proc-01), [PROC-02](#powiazania-proc-02) | [CEL-02](01_karta_projektu.md#cel-02) · [MOD-01](01_karta_projektu.md#mod-01), [MOD-03](01_karta_projektu.md#mod-03) | [Kontrola właściciela](05_bezpieczenstwo_eksploatacja.md#kontrola-wlasciciela) w API-09. [Plan odmów](#kontrola-rbac) i [kontrola danych osobowych](#kontrola-rodo) rozróżniają pomiar i próby dodatkowe. | [Test odczytu z dwóch kont](02_wymagania.md#pomiar-05) dla [FR-09](#wiersz-fr-09). Porównać odczyt własnych danych w [GWT-17](02_wymagania.md#gwt-17) z odmową w [GWT-18](02_wymagania.md#gwt-18). |
| <a name="wiersz-nfr-06"></a>[NFR-06](02_wymagania.md#nfr-06) Logowanie<br/>[PROC-03](#powiazania-proc-03) | [CEL-03](01_karta_projektu.md#cel-03) · [MOD-01](01_karta_projektu.md#mod-01), [MOD-06](01_karta_projektu.md#mod-06) | [ADR-003](#adr-003) przewiduje [drugi składnik](05_bezpieczenstwo_eksploatacja.md#sesja-logowania) przed udostępnieniem narzędzi redakcji. | [Próby z drugim składnikiem i bez niego](02_wymagania.md#pomiar-06) dla [FR-02](#wiersz-fr-02) i [FR-07](#wiersz-fr-07). Punktem wyjścia jest [GWT-20](02_wymagania.md#gwt-20). |
| <a name="wiersz-nfr-07"></a>[NFR-07](02_wymagania.md#nfr-07) Pozostały czas<br/>[PROC-02](#powiazania-proc-02) | [CEL-02](01_karta_projektu.md#cel-02) · [MOD-03](01_karta_projektu.md#mod-03), [MOD-05](01_karta_projektu.md#mod-05) | W historii na [UI-02](#powiazania-ui) obok terminu wygaśnięcia wyświetlać czas pozostały do końca (§3.2). | [Obserwacja pięciu osób](02_wymagania.md#pomiar-07) dla [FR-09](#wiersz-fr-09). Odczyt czasu z zamówienia A w [GWT-17](02_wymagania.md#gwt-17). |
| <a name="wiersz-nfr-08"></a>[NFR-08](02_wymagania.md#nfr-08) Przeglądarki<br/>[PROC-01](#powiazania-proc-01), [PROC-02](#powiazania-proc-02), [PROC-03](#powiazania-proc-03) | [CEL-01](01_karta_projektu.md#cel-01), [CEL-02](01_karta_projektu.md#cel-02), [CEL-03](01_karta_projektu.md#cel-03) · [MOD-01](01_karta_projektu.md#mod-01), [MOD-02](01_karta_projektu.md#mod-02), [MOD-03](01_karta_projektu.md#mod-03), [MOD-04](01_karta_projektu.md#mod-04), [MOD-05](01_karta_projektu.md#mod-05), [MOD-06](01_karta_projektu.md#mod-06) | Wspólny interfejs WWW dla obsługiwanych przeglądarek (§3.2). | [Zestawienie wyników według wersji](02_wymagania.md#pomiar-08) dla [FR-01](#wiersz-fr-01)–[FR-09](#wiersz-fr-09). W każdej wersji wykonać [GWT-01](02_wymagania.md#gwt-01)–[GWT-18](02_wymagania.md#gwt-18). |

### Jak interpretować wyniki

Powiązania z [celami biznesowymi](#cele-biznesowe) wskazują, którą czynność wspiera wymaganie. Mierniki z karty projektu pozostają hipotezami i wymagają osobnych danych.

- **CEL-01.** Cel ≥ 99% dotyczy przyznania prawa w ciągu 60 s od potwierdzenia zapłaty. Sonda sprawdza istniejące prawo. NFR-02 mierzy późniejsze żądanie odtworzenia. Żaden z tych pomiarów nie wyznacza czasu przyznania prawa.
- **CEL-02.** NFR-05 chroni historię zamówień, a NFR-07 sprawdza, czy klient odczyta pozostały czas. Próg ≤ 4 zgłoszeń na 100 wypożyczeń sprawdzamy w rejestrze zgłoszeń.
- **CEL-03.** NFR-06 ogranicza dostęp do publikacji, a NFR-01 dotyczy wyszukania opublikowanej ceny. Odsetek ofert bez korekty błędnej ceny (≥ 98%) ustalamy po 7 dniach obserwacji każdej oferty.

<a name="kontrola-dr"></a>

### Środowiska i weryfikacja po awarii

Poniższe próby planujemy w [środowisku testowym](05_bezpieczenstwo_eksploatacja.md#srodowiska). W DR-01 powtarzamy pomiary wydajności po odtworzeniu, w DR-02 podczas niedostępności bramki przy działającej bazie. Testy p95 wykonujemy poza pomiarem czasu przywrócenia. Miesięczną dostępność obliczamy z produkcyjnego rejestru sondy.

| Wymaganie i miara | [DR-01 — utrata bazy](05_bezpieczenstwo_eksploatacja.md#dr-01) | [DR-02 — niedostępność bramki](05_bezpieczenstwo_eksploatacja.md#dr-02) |
|---|---|---|
| [NFR-01](#wiersz-nfr-01) · [wyszukiwanie](02_wymagania.md#pomiar-01) | Sprawdzić katalog i ceny po odtworzeniu. Dla 100 użytkowników i 10 000 wyszukiwań p95 ≤ 500 ms. | Przy braku odpowiedzi operatora powtórzyć tę samą próbę. Oczekujemy właściwych cen, pustych list dla braku oferty i p95 ≤ 500 ms. |
| [NFR-02](#wiersz-nfr-02) · [decyzja](02_wymagania.md#pomiar-02) | Po sprawdzeniu dat praw wykonać 30 000 prób przy 50 żądaniach/s. Wymagamy p95 ≤ 1 s i odmowy po wygaśnięciu. | Powtórzyć pomiar na potwierdzonych prawach z tym samym progiem. Osobno sprawdzić, że próba bez potwierdzenia nie daje prawa. |
| [NFR-03](#wiersz-nfr-03) · [sonda](05_bezpieczenstwo_eksploatacja.md#monitoring) | Po uzgodnieniu płatności pierwsza poprawna odpowiedź API-09 w ciągu 5 s kończy pomiar RTO. W produkcji wliczyć każdą brakującą i błędną próbę do budżetu miesiąca. | Odczytać opłacone zamówienie bez uruchomienia filmu. Oczekujemy lokalnej odpowiedzi w ciągu 5 s. Zestawić wynik z osobnym alarmem operatora. Próg miesięczny wynosi 99,5%. |
| [NFR-04](#wiersz-nfr-04) · [próba odtworzenia](05_bezpieczenstwo_eksploatacja.md#proba-dr) | Zmierzyć utratę zapisów przed uzupełnieniem z zewnątrz (≤ 15 min). Od awarii do udanej sondy po uzgodnieniu ma upłynąć ≤ 120 min. Brak ciągłego punktu oznacza niepowodzenie. | Zależność przy jednoczesnej awarii. Czekanie na wynik potrzebny do uzgodnienia w DR-01 wliczyć do RTO. Przy awarii samej bramki rozliczyć zaległe próby i zmierzyć czas powrotu obu kanałów osobno. |

**Wspólna kontrola.** W obu scenariuszach wykonać [uzgodnienie](05_bezpieczenstwo_eksploatacja.md#uzgodnienie-dr) według [ADR-004](#adr-004) i [SEQ-01](04_dane_i_logika.md#seq-01). Dla [API-11](04_dane_i_logika.md#api-11) sprawdzić [powtórzenia i konflikty](#kontrola-platnosci). Dodatkowo w DR-01 zasymulować utratę całej próby. Nieznany identyfikator daje `404`, bez nowego prawa. Uzgodnić brak z wykazem symulatora. Dla zachowanego wypożyczenia porównać identyfikator i [pierwotny termin](#granica-czasu) przed powtórzeniem potwierdzenia i po nim.

<a name="powiazania-architektury"></a>

### Powiązania ze szkicem architektury

| Element projektu | Wymagania i procesy | Co sprawdzamy w projekcie |
|---|---|---|
| [C4-01](03_architektura.md#c4-01) | [ACT-01–03](02_wymagania.md#act-01), [PROC-01](#powiazania-proc-01), [PROC-02](#powiazania-proc-02), [PROC-03](#powiazania-proc-03) | Fanta rejestruje gościa jako klienta i uwierzytelnia klientów oraz redaktorów. Operator rozlicza płatność, Fanta rozstrzyga o dostępie, a dostawca przesyła film. |
| [C4-02 — Web](03_architektura.md#c4-02) | [FR-01](#wiersz-fr-01), [FR-02](#wiersz-fr-02), [FR-06](#wiersz-fr-06), [FR-07](#wiersz-fr-07), [FR-09](#wiersz-fr-09), [NFR-07](#wiersz-nfr-07), [NFR-08](#wiersz-nfr-08) | Przeglądarka korzysta z API. Historia pokazuje status i pozostały czas, bez bezpośredniego dostępu do bazy. |
| [C4-02 — API i baza](03_architektura.md#c4-02) | [FR-02](#wiersz-fr-02), [FR-03](#wiersz-fr-03), [FR-04](#wiersz-fr-04), [FR-05](#wiersz-fr-05), [FR-06](#wiersz-fr-06), [FR-08](#wiersz-fr-08), [FR-09](#wiersz-fr-09), [NFR-01–06](#powiazania-nfr) | API sprawdza w bazie konto i sesję logowania. Ścieżki płatności i odtwarzania mają osobne punkty zapisu. API kontroluje właściciela, a termin nie zmienia się po wznowieniu. |
| [ADR-001](adr/ADR-001-styl-architektury.md) | [FR-04](#wiersz-fr-04), [FR-05](#wiersz-fr-05), [FR-08](#wiersz-fr-08), [FR-09](#wiersz-fr-09), [NFR-02](#wiersz-nfr-02), [NFR-03](#wiersz-nfr-03), [NFR-04](#wiersz-nfr-04), [NFR-05](#wiersz-nfr-05) | Oceniamy spójność zapisu, dodatkowe wywołania sieciowe, skalowanie, koszty wdrożenia i odtwarzanie po awarii. |
| [ADR-002](adr/ADR-002-model-danych.md) | [FR-03](#wiersz-fr-03), [FR-04](#wiersz-fr-04), [FR-05](#wiersz-fr-05), [FR-08](#wiersz-fr-08), [FR-09](#wiersz-fr-09), [NFR-02](#wiersz-nfr-02), [NFR-04](#wiersz-nfr-04), [NFR-05](#wiersz-nfr-05) | Sprawdzamy [reguły integralności](#powiazania-ri), czas decyzji przy blokadach, izolację kont i spójność po odtworzeniu. |
| <a name="adr-003"></a>[ADR-003](adr/ADR-003-logowanie.md) · [§5.1](05_bezpieczenstwo_eksploatacja.md#sesja-logowania) | [FR-02](#wiersz-fr-02), [FR-06](#wiersz-fr-06), [NFR-06](#wiersz-nfr-06) | Sprawdzić zajęty login i próbę nadania roli redaktora ([GWT-12](02_wymagania.md#gwt-12), [GWT-24](02_wymagania.md#gwt-24)). W [próbach kontrolnych](05_bezpieczenstwo_eksploatacja.md#kontrola-logowania) odróżnić wylogowanie na jednym urządzeniu od blokady konta, porównać daty wypożyczenia i sprawdzić drugi składnik redaktora ([GWT-20](02_wymagania.md#gwt-20)). |
| <a name="adr-004"></a>[ADR-004](adr/ADR-004-platnosci.md) · [C4-02](03_architektura.md#c4-02) | [FR-04](#wiersz-fr-04), [FR-09](#wiersz-fr-09), [RB-02](02_wymagania.md#rb-02) · [PROC-01](#powiazania-proc-01) | W [SEQ-01](04_dane_i_logika.md#seq-01) porównać skutek powiadomienia i odczytu stanu. [Próby kontrolne](#kontrola-platnosci) obejmują opóźnienie, konflikt i powtórzenie. |

<a name="komponenty-api"></a>

### C4-03 — kontrola komponentów API

[Komponenty jednego API](03_architektura.md#c4-03) odpowiadają za poniższe operacje. Przypadki służą do przeglądu projektu i przyszłych testów. Dla [proponowanego stosu](03_architektura.md#stos) obowiązują [warunki pomiarów NFR](#powiazania-nfr).

| Moduł i proces | Wymagania | Kontrakty | Przypadek kontrolny |
|---|---|---|---|
| Konto · [PROC-01](#powiazania-proc-01), [PROC-03](#powiazania-proc-03) | [FR-02](#wiersz-fr-02), [FR-06](#wiersz-fr-06), [NFR-06](#wiersz-nfr-06) | [API-02](04_dane_i_logika.md#api-02), [API-06](04_dane_i_logika.md#api-06), [API-10](04_dane_i_logika.md#api-10) | Rejestracja nie nadaje roli redaktora. Sprawdzić [drugi składnik i odwołanie sesji](05_bezpieczenstwo_eksploatacja.md#kontrola-logowania) także po zmianie węzła. |
| Katalog · [PROC-01](#powiazania-proc-01), [PROC-03](#powiazania-proc-03) | [FR-01](#wiersz-fr-01), [NFR-01](#wiersz-nfr-01) | [API-01](04_dane_i_logika.md#api-01) | Po wycofaniu publikacji z powodu błędu zapisu wyszukiwanie nie zwraca nowej oferty. Zmierzyć p95 dla katalogu testowego. |
| Zamówienie · [PROC-01](#powiazania-proc-01), [PROC-02](#powiazania-proc-02) | [FR-03](#wiersz-fr-03), [FR-09](#wiersz-fr-09), [NFR-05](#wiersz-nfr-05), [NFR-07](#wiersz-nfr-07) | [API-03](04_dane_i_logika.md#api-03), [API-09](04_dane_i_logika.md#api-09) | W [SEQ-01](04_dane_i_logika.md#seq-01) zmiana ceny blokuje zamówienie. [Filtr historii](#kontrola-rbac) nie ujawnia cudzych danych. Porównać termin przed wznowieniem i po nim. |
| Płatność · [PROC-01](#powiazania-proc-01) | [FR-04](#wiersz-fr-04), [RB-02](02_wymagania.md#rb-02), [NFR-03](#wiersz-nfr-03), [NFR-04](#wiersz-nfr-04) | [API-04](04_dane_i_logika.md#api-04), [API-11](04_dane_i_logika.md#api-11) | W [SEQ-01](04_dane_i_logika.md#seq-01) odrzucić duplikat bez uwierzytelnienia operatora. [Zgodne powiadomienie i odczyt po restarcie](#kontrola-platnosci) dają jedno wypożyczenie bez aktywacji. |
| Odtwarzanie · [PROC-02](#powiazania-proc-02) | [FR-05](#wiersz-fr-05), [FR-08](#wiersz-fr-08), [NFR-02](#wiersz-nfr-02) | [API-05](04_dane_i_logika.md#api-05), [API-08](04_dane_i_logika.md#api-08), [API-12](04_dane_i_logika.md#api-12) | W [SEQ-02](04_dane_i_logika.md#seq-02) odmowa przed aktywacją nie ustala dat. Cudze żądanie zatrzymania nie dociera do adaptera. W [chwili wygaśnięcia](#granica-czasu) nie można odnowić zgody. |
| Redakcja · [PROC-03](#powiazania-proc-03) | [FR-07](#wiersz-fr-07), [NFR-06](#wiersz-nfr-06), [NFR-08](#wiersz-nfr-08) | [API-07](04_dane_i_logika.md#api-07) | W [SEQ-03](04_dane_i_logika.md#seq-03) klient nie może publikować nawet z pominięciem Web. Błąd zapisu zdarzenia wycofuje także ofertę i nowy film. |

<a name="powiazania-dane-api"></a>

### Powiązania danych, sekwencji i API

[Zestawienie operacji](04_dane_i_logika.md#kontrakty-api) obejmuje wszystkie historie Must Have. W każdej próbie sprawdzamy odpowiedź i skutek w [ERD-01](04_dane_i_logika.md#erd-01). Wyszukiwanie i rejestracja poprzedzają [SEQ-01](04_dane_i_logika.md#seq-01). Logowanie i wylogowanie opisuje [ADR-003](#adr-003). Poniższe przypadki są planem weryfikacji.

| Wymaganie | Kontrakty | Dane i przebieg | Co sprawdzamy |
|---|---|---|---|
| [FR-01](#wiersz-fr-01) | [API-01](04_dane_i_logika.md#api-01) | [Film](04_dane_i_logika.md#film), [Offer](04_dane_i_logika.md#offer) · [PROC-01](#powiazania-proc-01) | Wyszukać tytuł z opublikowaną ceną, potem tytuł bez dostępnej oferty. Sprawdzić pustą listę i brak roboczej ceny. [GWT-01](02_wymagania.md#gwt-01), [GWT-02](02_wymagania.md#gwt-02), [GWT-19](02_wymagania.md#gwt-19). |
| [FR-02](#wiersz-fr-02) | [API-02](04_dane_i_logika.md#api-02), [API-10](04_dane_i_logika.md#api-10) | [Account](04_dane_i_logika.md#account) · [§5.1](05_bezpieczenstwo_eksploatacja.md#sesja-logowania) | Po zalogowaniu klient widzi tylko swoje zamówienia. Błędne dane nie dają sesji. Redaktor przechodzi drugi krok przed publikacją. Po wylogowaniu powtórzyć odczyt na starej sesji (`401`). [GWT-03](02_wymagania.md#gwt-03), [GWT-04](02_wymagania.md#gwt-04), [GWT-20](02_wymagania.md#gwt-20). |
| [FR-03](#wiersz-fr-03) | [API-03](04_dane_i_logika.md#api-03) | [Account](04_dane_i_logika.md#account), [Offer](04_dane_i_logika.md#offer), [RentalOrder](04_dane_i_logika.md#rental-order) · [SEQ-01](04_dane_i_logika.md#seq-01) | Sprawdzić zamówienie jednego filmu, odmowę dla gościa i zachowanie kwoty. Ten sam klucz z tymi samymi danymi zwraca jedno zamówienie, ze zmienioną kwotą daje `409`. [GWT-05](02_wymagania.md#gwt-05), [GWT-06](02_wymagania.md#gwt-06), [GWT-21](02_wymagania.md#gwt-21). |
| [FR-04](#wiersz-fr-04) | [API-04](04_dane_i_logika.md#api-04), [API-11](04_dane_i_logika.md#api-11) | [RentalOrder](04_dane_i_logika.md#rental-order), [Payment](04_dane_i_logika.md#payment), [Rental](04_dane_i_logika.md#rental) · [SEQ-01](04_dane_i_logika.md#seq-01) | Odmowa lub brak potwierdzenia nie daje prawa. Kolejna dozwolona próba dotyczy tego samego zamówienia. Powtórzenie potwierdzenia zachowuje jedno prawo bez uruchamiania zegara. Przy próbie zapłaty za cudze zamówienie operator nie dostaje zlecenia. [ADR-004](#adr-004) i [próby po awarii](#kontrola-platnosci) obejmują uzgadnianie wyniku. [GWT-07](02_wymagania.md#gwt-07), [GWT-08](02_wymagania.md#gwt-08), [GWT-22](02_wymagania.md#gwt-22), [GWT-31](02_wymagania.md#gwt-31). |
| [FR-05](#wiersz-fr-05) | [API-05](04_dane_i_logika.md#api-05), [API-12](04_dane_i_logika.md#api-12) | [Rental](04_dane_i_logika.md#rental), [PlaybackSession](04_dane_i_logika.md#playback-session) · [SEQ-02](04_dane_i_logika.md#seq-02) | Porównać daty przed pierwszą zgodą i po niej. Sprawdzić odmowę dla cudzego prawa i przy braku miejsca. Powtórzenie żądania z tym samym kluczem i odnowienie zgody zachowują jeden seans i termin. [GWT-09](02_wymagania.md#gwt-09), [GWT-10](02_wymagania.md#gwt-10), [GWT-23](02_wymagania.md#gwt-23), [GWT-30](02_wymagania.md#gwt-30), [GWT-32](02_wymagania.md#gwt-32). |
| [FR-06](#wiersz-fr-06) | [API-06](04_dane_i_logika.md#api-06) | [Account](04_dane_i_logika.md#account) · [PROC-01](#powiazania-proc-01) | Założyć jedno konto klienta, powtórzyć login i spróbować nadać sobie rolę redaktora. Sprawdzić brak sesji po rejestracji. [GWT-11](02_wymagania.md#gwt-11), [GWT-12](02_wymagania.md#gwt-12), [GWT-24](02_wymagania.md#gwt-24). |
| [FR-07](#wiersz-fr-07) | [API-07](04_dane_i_logika.md#api-07) | [Account](04_dane_i_logika.md#account), [Film](04_dane_i_logika.md#film), [Offer](04_dane_i_logika.md#offer), [AuditEvent](04_dane_i_logika.md#audit-event) · [SEQ-03](04_dane_i_logika.md#seq-03) | Sprawdzić publikację w obu wariantach filmu. Po odmowie z powodu braku uprawnień, błędzie ceny lub konflikcie porównać katalog i dziennik ze stanem sprzed próby. [GWT-13](02_wymagania.md#gwt-13), [GWT-14](02_wymagania.md#gwt-14), [GWT-25](02_wymagania.md#gwt-25). |
| [FR-08](#wiersz-fr-08) | [API-08](04_dane_i_logika.md#api-08), [API-05](04_dane_i_logika.md#api-05), [API-12](04_dane_i_logika.md#api-12) | [Rental](04_dane_i_logika.md#rental), [PlaybackSession](04_dane_i_logika.md#playback-session) · [SEQ-02](04_dane_i_logika.md#seq-02) | Zakończyć seans i sprawdzić zwolnienie miejsca. Wznowić sekundę przed terminem. Na [granicy 72 godzin](#granica-czasu) transmisja ustaje bez wywołania API-08. Próby rozpoczęcia i kontynuacji seansu dają `403`. [GWT-15](02_wymagania.md#gwt-15), [GWT-16](02_wymagania.md#gwt-16), [GWT-26](02_wymagania.md#gwt-26). |
| [FR-09](#wiersz-fr-09) | [API-09](04_dane_i_logika.md#api-09) | [RentalOrder](04_dane_i_logika.md#rental-order), [Offer](04_dane_i_logika.md#offer), [Film](04_dane_i_logika.md#film), [Payment](04_dane_i_logika.md#payment), [Rental](04_dane_i_logika.md#rental) · [SEQ-01](04_dane_i_logika.md#seq-01) i [ST-01](04_dane_i_logika.md#st-01) | Sprawdzić własne zamówienia po odmowie, bez wyniku, przed aktywacją i po niej. Odczyt nie zmienia dat. Dla wskazanego zamówienia gość otrzymuje `401`, redaktor `403`, inny klient `404` bez danych. Po wycofaniu oferty sprawdzić propozycję RB-06. [GWT-17](02_wymagania.md#gwt-17), [GWT-18](02_wymagania.md#gwt-18), [GWT-27](02_wymagania.md#gwt-27), [GWT-28](02_wymagania.md#gwt-28), [GWT-29](02_wymagania.md#gwt-29). |

**Przekazanie danych między operacjami.** W [PROC-01](#powiazania-proc-01) cena z API-01 staje się kwotą w API-03. Po zleceniu w API-04 wynik z API-11 lub kontroli stanu widać w API-09. Dopiero gdy historia zawiera `rental_id`, Web może wywołać API-05. W [PROC-02](#powiazania-proc-02) API-12 i API-08 używają `playback_session_id` z API-05. W [PROC-03](#powiazania-proc-03) po logowaniu przez API-02 publikujemy przez API-07 i sprawdzamy widoczność oferty przez API-01.

<a name="kontrola-rbac"></a>

### Kontrola dostępu do danych i skutków odmowy

[Macierz RBAC](05_bezpieczenstwo_eksploatacja.md#rbac) określa uprawnienia dla 12 operacji. Poniżej opisano plan prób. W każdej próbie z dwoma klientami zasób należy do A, a B ma ważną sesję na innym koncie. Do próby płatności przygotować osobne nieopłacone zamówienie, do próby aktywacji opłacone wypożyczenie bez dat, a do prób zarządzania seansem aktywny seans przed terminem.

**Pomiar [NFR-05](#wiersz-nfr-05).** Dla każdej ze [100 par kont](02_wymagania.md#pomiar-05) najpierw sprawdzić, czy A otrzymuje `200` i szczegóły swojego zamówienia z [API-09](04_dane_i_logika.md#api-09). Następnie B podaje ten sam `order_id`. Wymagamy 100 odmów na 100 prób i zera ujawnień tytułu, kwoty, stanu płatności, terminu dostępu lub danych właściciela ([GWT-18](02_wymagania.md#gwt-18)). Proponowana odpowiedź to `404` jak dla nieistniejącego zamówienia. Błąd usługi nie zalicza próby. Brak poprawnego odczytu przez A wymaga wyjaśnienia przed oceną odmowy dla B.

**Próby dodatkowe.** Poniższe przypadki sprawdzają granice uprawnień poza próbą 100 par. Dla operacji na cudzym obiekcie porównać odpowiedź z odpowiedzią dla nieistniejącego identyfikatora oraz stan danych przed żądaniem i po nim.

| Operacja i powiązanie | Próba | Oczekiwany wynik |
|---|---|---|
| [API-09](04_dane_i_logika.md#api-09) · [FR-09](#wiersz-fr-09) | B pobiera listę bez filtra. Gość i redaktor podają identyfikator zamówienia A. | Lista B pomija zamówienia A. Gość otrzymuje `401` ([GWT-27](02_wymagania.md#gwt-27)), redaktor `403` ([GWT-28](02_wymagania.md#gwt-28)). |
| [API-04](04_dane_i_logika.md#api-04) · [FR-04](#wiersz-fr-04) | B zleca płatność za zamówienie A ([GWT-31](02_wymagania.md#gwt-31)). | `404`, liczba prób płatności bez zmian, zero zleceń do operatora. |
| [API-05](04_dane_i_logika.md#api-05) · [FR-05](#wiersz-fr-05) | B próbuje aktywować wypożyczenie A ([GWT-32](02_wymagania.md#gwt-32)). | `404`, brak nowego seansu. Obie daty pozostają puste. |
| [API-08](04_dane_i_logika.md#api-08) · [FR-08](#wiersz-fr-08) | B próbuje zakończyć seans A. Następnie A kończy seans i obaj ponawiają żądanie. | Pierwsze `404` dla B pozostawia transmisję i zajęte miejsce, `status = ACTIVE`, `ended_at = null`. A otrzymuje `204` za każdym razem, B nadal `404`. Miejsce zwalnia się raz. [Kontrola właściciela](05_bezpieczenstwo_eksploatacja.md#kontrola-wlasciciela). |
| [API-12](04_dane_i_logika.md#api-12) · [FR-05](#wiersz-fr-05), [FR-08](#wiersz-fr-08) | B wysyła `RENEW` dla seansu A. | `404`, brak odnowienia u dostawcy. Stan seansu i termin A pozostają bez zmian. |
| [API-11](04_dane_i_logika.md#api-11) · [ADR-004](#adr-004) | Przesłać wynik z samą sesją klienta, potem z tożsamością techniczną bez wymaganego uprawnienia. | Odpowiednio `401` i `403` przed odczytem zamówienia. Brak zmiany wyniku i prawa. [Dostęp operatora](05_bezpieczenstwo_eksploatacja.md#operator-api-11). |

<a name="kontrola-rodo"></a>

### Ochrona danych osobowych i retencja

[§5.2](05_bezpieczenstwo_eksploatacja.md#rodo) łączy [oznaczenia B i P w ERD-01](04_dane_i_logika.md#slownik-danych) z celami i odbiorcami. Poniżej przedstawiono **plan prób** na danych syntetycznych. Podstawy, okresy i role dostawców wymagają uzgodnienia. Do wyniku [NFR-05](#wiersz-nfr-05) wliczamy wyłącznie [próbę odczytu zamówienia dla 100 par kont](#kontrola-rbac).

| Dane i powiązanie | Próba ochrony danych | Oczekiwany wynik |
|---|---|---|
| Account, poświadczenia i sesje · [ADR-003](#adr-003), [FR-02](#wiersz-fr-02), [FR-06](#wiersz-fr-06), [NFR-06](#wiersz-nfr-06) | Po wylogowaniu użyć starego ciasteczka. Sprawdzić logi dla nieudanego logowania redaktora. | Brak dostępu do historii. Logi nie zawierają hasła, odpowiedzi WebAuthn ani identyfikatora sesji. |
| RentalOrder, Film, Offer · [FR-03](#wiersz-fr-03), [FR-09](#wiersz-fr-09), [NFR-05](#wiersz-nfr-05) | Porównać zakres [API-09](04_dane_i_logika.md#api-09) i kopii danych A przy zamówieniu tego samego filmu przez B. | Oba zbiory pomijają dane B. Kopia uwzględnia też dane A spoza historii objęte wnioskiem. |
| Payment i operator · [FR-04](#wiersz-fr-04), [ADR-004](#adr-004) | Porównać zlecenie [API-04](04_dane_i_logika.md#api-04), wynik [API-11](04_dane_i_logika.md#api-11) i zapis po rozliczeniu. | Do operatora trafiają identyfikator próby, kwota i waluta. Brak loginu i filmu. Po weryfikacji pozostają pola wyniku bez surowego komunikatu i danych karty. |
| Rental, PlaybackSession i [dostawca](04_dane_i_logika.md#dostawca-odtwarzania) · [FR-05](#wiersz-fr-05), [FR-08](#wiersz-fr-08) | Prześledzić gotowość, zgodę, wznowienie i zatrzymanie. Po zakończeniu sprawdzić dane seansu i historii według [tabeli retencji](05_bezpieczenstwo_eksploatacja.md#zakres-danych). | Gotowość wymaga tylko referencji filmu. Wznowienie zachowuje termin. Po uzgodnieniu końca i upływie okna ponowień seans jest usunięty, historia podlega odrębnemu terminowi. |
| AuditEvent i logi · [FR-07](#wiersz-fr-07), opcjonalnie [FR-14](#wiersz-fr-14), [RBAC](05_bezpieczenstwo_eksploatacja.md#rbac) | Powiązać zdarzenie bez autora z próbą płatności przez `resource_id`. Sprawdzić widok redaktora i rotację po uzgodnionych okresach. | Zdarzenie podlega analizie wniosku klienta. Redaktor widzi w swoim dzienniku wyłącznie własne publikacje. Wygasłe wpisy bez wyjątku retencyjnego znikają. |
| Kopie i WAL · [NFR-04](#wiersz-nfr-04), [ADR-003](#adr-003) | Po [wykonaniu wniosku](05_bezpieczenstwo_eksploatacja.md#prawa-osob) i odwołaniu sesji odtworzyć starszą kopię w izolacji. | Przed otwarciem dostępu ponownie zastosowano korekty, ograniczenia i usunięcia. Stare ciasteczko nie działa. Zapis kontroli nie zawiera usuniętych treści. |

<a name="kontrola-platnosci"></a>

### Kontrola płatności po awarii i przy powtórzeniu wyniku

Plan sprawdzenia [ADR-004](#adr-004) z symulatorem operatora. Dla każdej próby kontrolnej przygotować osobne zamówienie A na 12,00 PLN i próbę P. Przebieg według [SEQ-01](04_dane_i_logika.md#seq-01), zapis zgodny z [RI-02](04_dane_i_logika.md#ri-02). Porównać dane próby, liczbę wypożyczeń dla A i stan w [API-09](04_dane_i_logika.md#api-09).

| Przypadek | Działanie | Oczekiwany wynik |
|---|---|---|
| Utrata odpowiedzi na zlecenie | Po wysłaniu zlecenia zatrzymać API przed zapisem referencji operatora. Po restarcie zasymulować brak wyniku. Ponowić [API-04](04_dane_i_logika.md#api-04) najpierw z tym samym, potem z nowym kluczem. | Po upływie czasu oczekiwania P ma stan `UNKNOWN`, A ma stan `PAYMENT_UNCONFIRMED`, brak prawa. Odpowiednio `200` z P i `409`. Operator otrzymał jedno zlecenie. |
| Zapłata podczas awarii | Pominąć powiadomienie. Po restarcie zwrócić zgodne potwierdzenie przy odczycie po `payment_id`. Następnie dostarczyć ten sam wynik do [API-11](04_dane_i_logika.md#api-11). | Już po odczycie widać `CONFIRMED`, `PAID` i jedno prawo. Powiadomienie otrzymuje `204`. Daty aktywacji i wygaśnięcia są puste ([GWT-07](02_wymagania.md#gwt-07)). |
| Dwa źródła i utrata odpowiedzi | Dostarczyć potwierdzenie równocześnie obiema drogami. Po pierwszej zgodzie na odtworzenie ponowić powiadomienie, jak po utracie odpowiedzi `204`. | Jeden `rental_id`. Kopia otrzymuje `204`. Czasy potwierdzenia, przyznania prawa i [początku oraz końca 72 godzin](#granica-czasu) zachowują pierwotne wartości ([GWT-22](02_wymagania.md#gwt-22)). |
| Niezgodna należność | Przesłać do API-11 potwierdzenie 11,00 PLN zamiast 12,00 PLN. Powtórzyć z poprawną kwotą i inną walutą. | Dwa razy `409`, brak rozliczenia i prawa. Rozbieżność wymaga wyjaśnienia. |
| Odmowa i sprzeczne potwierdzenie | Przesłać odmowę dla P, następnie potwierdzenie tej samej transakcji. | Najpierw `204` i `REJECTED`, potem `409`. A pozostaje `UNPAID` bez prawa ([GWT-08](02_wymagania.md#gwt-08)). |
| Awaria zapisu | Przy pierwszym potwierdzeniu wymusić błąd przed zapisem wypożyczenia, potem dostarczyć wynik ponownie. | Po `503` brak częściowego rozliczenia. Po udanym powtórzeniu `204` i dokładnie jedno prawo. |

<a name="powiazania-ri"></a>

### Integralność danych i pokrycie ERD-01

[ADR-002](adr/ADR-002-model-danych.md) opisuje proponowane transakcje w API i bazie z [C4-02](03_architektura.md#c4-02). [Słownik danych](04_dane_i_logika.md#slownik-danych) podaje ograniczenia pól. Przykłady poniżej służą do przeglądu projektu. Warunki oznaczone jako propozycje w [RB-01–06](02_wymagania.md#rb-01) nadal wymagają uzgodnienia.

| Reguły | Wymagania i encje | Przypadek do sprawdzenia |
|---|---|---|
| [RB-01](02_wymagania.md#rb-01) → [RI-01](04_dane_i_logika.md#ri-01) | [FR-03](#wiersz-fr-03) · [Offer](04_dane_i_logika.md#offer), [RentalOrder](04_dane_i_logika.md#rental-order) | [GWT-21](02_wymagania.md#gwt-21). Po zmianie ceny z 12 na 15 zł zamówienie zachowuje 12 zł i PLN. Bezpośrednia próba zmiany należności powinna się nie powieść. |
| [RB-02](02_wymagania.md#rb-02) → [RI-02](04_dane_i_logika.md#ri-02) | [FR-04](#wiersz-fr-04), [FR-09](#wiersz-fr-09) · RentalOrder, [Payment](04_dane_i_logika.md#payment), [Rental](04_dane_i_logika.md#rental) | [GWT-08](02_wymagania.md#gwt-08), [GWT-22](02_wymagania.md#gwt-22), [GWT-31](02_wymagania.md#gwt-31). Zlecenie za cudze zamówienie nie trafia do operatora. Odrzucona próba dla własnego zamówienia pozostaje w historii prób. Dwa identyczne potwierdzenia kolejnej dozwolonej próby dają jedno prawo bez dat aktywacji i wygaśnięcia. |
| [RB-03](02_wymagania.md#rb-03) → [RI-03](04_dane_i_logika.md#ri-03) | [FR-05](#wiersz-fr-05), [FR-09](#wiersz-fr-09), [NFR-02](#wiersz-nfr-02) · Rental, [PlaybackSession](04_dane_i_logika.md#playback-session) | [GWT-09](02_wymagania.md#gwt-09), [GWT-23](02_wymagania.md#gwt-23), [GWT-32](02_wymagania.md#gwt-32). Przy dwóch równoczesnych żądaniach pierwsza zgoda wyznacza jedną parę dat. Odmowa obcemu klientowi nie uruchamia zegara. |
| [RB-04](02_wymagania.md#rb-04) → [RI-04](04_dane_i_logika.md#ri-04) | [FR-05](#wiersz-fr-05), [FR-08](#wiersz-fr-08), [FR-09](#wiersz-fr-09) · Rental, PlaybackSession | [GWT-26](02_wymagania.md#gwt-26). Porównać termin w historii przed wznowieniem i po nim. Termin jest ten sam. W chwili wygaśnięcia ustaje też dostęp w trwającym seansie. |
| [RB-05](02_wymagania.md#rb-05) → [RI-05](04_dane_i_logika.md#ri-05) | [FR-05](#wiersz-fr-05), [NFR-02](#wiersz-nfr-02) · [Account](04_dane_i_logika.md#account), RentalOrder, Rental, PlaybackSession | [GWT-23](02_wymagania.md#gwt-23), [GWT-30](02_wymagania.md#gwt-30). Przy jednym wolnym miejscu tylko jedno z dwóch poprawnych żądań uzyska zgodę. Sprawdzić także wariant z różnymi wypożyczeniami tego samego konta. Ponowienie tej samej próby nie zajmuje kolejnego miejsca. |
| [RB-06](02_wymagania.md#rb-06) → [RI-06](04_dane_i_logika.md#ri-06) | [FR-03](#wiersz-fr-03), [FR-09](#wiersz-fr-09), [FR-10](#wiersz-fr-10) · Offer, RentalOrder, Payment, Rental | [GWT-29](02_wymagania.md#gwt-29), [GWT-33](02_wymagania.md#gwt-33). Po wycofaniu oferty nowe zamówienie jest niemożliwe. W proponowanym wariancie wcześniejsze prawo zachowuje termin i pozostaje w historii. |

| Pozostałe powiązania modelu | Dane i oczekiwany wynik |
|---|---|
| [FR-01](#wiersz-fr-01), [FR-07](#wiersz-fr-07) · [PROC-03](#powiazania-proc-03) | [Film](04_dane_i_logika.md#film) i Offer. Wyszukiwanie zwraca opublikowaną ofertę. Bez ceny publikacja nie powiedzie się ([GWT-19](02_wymagania.md#gwt-19), [GWT-25](02_wymagania.md#gwt-25)). |
| [FR-02](#wiersz-fr-02), [FR-06](#wiersz-fr-06), [FR-09](#wiersz-fr-09), [NFR-05](#wiersz-nfr-05) | Account i RentalOrder. Zajęty login nie pozwala przejąć konta. Redaktor nie odczyta cudzych zamówień ([GWT-12](02_wymagania.md#gwt-12), [GWT-28](02_wymagania.md#gwt-28)). |
| [FR-07](#wiersz-fr-07), [FR-14](#wiersz-fr-14) · [PROC-03](#powiazania-proc-03) | [AuditEvent](04_dane_i_logika.md#audit-event), Account, Offer i Film. Opcjonalny dziennik pokazuje własne publikacje z tytułem i czasem, bez danych klientów ([GWT-37](02_wymagania.md#gwt-37)). |

<a name="powiazania-sekwencji"></a>

### Stany prawa i sekwencje operacji

[ST-01](04_dane_i_logika.md#st-01) opisuje prawo klienta. [SEQ-01](04_dane_i_logika.md#seq-01) pokazuje, jak to prawo powstaje, a [SEQ-02](04_dane_i_logika.md#seq-02) pokazuje, kiedy zaczyna biec termin. [SEQ-03](04_dane_i_logika.md#seq-03) dotyczy publikacji w katalogu. We wszystkich sekwencjach Web komunikuje się z bazą przez API zgodnie z [C4-02](03_architektura.md#c4-02).

| Model i proces | Wymagania i dane | Przypadek do sprawdzenia |
|---|---|---|
| [ST-01](04_dane_i_logika.md#st-01) · [PROC-01](#powiazania-proc-01) i [PROC-02](#powiazania-proc-02) | [FR-04](#wiersz-fr-04), [FR-05](#wiersz-fr-05), [FR-08](#wiersz-fr-08), [FR-09](#wiersz-fr-09) · [Rental](04_dane_i_logika.md#rental) | Po zapłacie oba pola czasu są puste. Pierwsza zgoda wyznacza jeden termin. W historii sprawdzić [ostatnią sekundę i wygaśnięcie](#granica-czasu) zgodnie z [RI-03](04_dane_i_logika.md#ri-03) i [RI-04](04_dane_i_logika.md#ri-04). |
| [SEQ-02](04_dane_i_logika.md#seq-02) · [PROC-02](#powiazania-proc-02) | [FR-05](#wiersz-fr-05), [NFR-02](#wiersz-nfr-02) · Rental, [PlaybackSession](04_dane_i_logika.md#playback-session) | Wymusić odmowę dostawcy przed pierwszą zgodą. Sprawdzić brak nowego seansu, wolne miejsce i obie daty równe `NULL`. Po udanej próbie liczyć 72 godziny od zgody ([GWT-09](02_wymagania.md#gwt-09)). W pomiarze uwzględnić oczekiwanie na dostawcę. |
| [SEQ-02](04_dane_i_logika.md#seq-02) · [RI-05](04_dane_i_logika.md#ri-05) | [FR-05](#wiersz-fr-05), [FR-08](#wiersz-fr-08) · Account, PlaybackSession | Sprawdzić równoczesne żądania i brak miejsca ([GWT-23](02_wymagania.md#gwt-23), [GWT-30](02_wymagania.md#gwt-30)). Zakończenie zwalnia miejsce. Wznowienie zachowuje termin, a wygaśnięcie kończy również trwający seans ([GWT-26](02_wymagania.md#gwt-26)). Zwolnienie po przerwaniu wymaga uzgodnienia. |
| [SEQ-03](04_dane_i_logika.md#seq-03) · [PROC-03](#powiazania-proc-03) | [FR-02](#wiersz-fr-02), [FR-07](#wiersz-fr-07) · Account, [Film](04_dane_i_logika.md#film), [Offer](04_dane_i_logika.md#offer), [AuditEvent](04_dane_i_logika.md#audit-event) | Sprawdzić publikację dla obu wariantów filmu, odmowę przy braku uprawnień i błąd ceny ([GWT-13](02_wymagania.md#gwt-13), [GWT-14](02_wymagania.md#gwt-14), [GWT-25](02_wymagania.md#gwt-25)). Przy duplikacie lub awarii zapisu zdarzenia porównać katalog i dziennik ze stanem sprzed próby. Żaden częściowy zapis nie może pozostać. |

## 6.3. Kontrola pokrycia

<a name="pokrycie"></a>Każdy identyfikator liczymy raz. FR-02 i FR-09 występują w dwóch procesach. Scenariusze oznaczone jako propozycje pozostają do uzgodnienia.

| Miara | Stan prac nad v0.9 |
|---|---|
| Aktorzy powiązani z interesariuszami i kolumnami macierzy uprawnień | 3 z 3 |
| Aktorzy z co najmniej jedną historią w rozdziale 2.3 | 3 z 3, w tym [FR-07](#wiersz-fr-07) dla redaktora katalogu. |
| Mierniki powiązane z interesariuszami i modułami | 3 z 3. Wartości do potwierdzenia. |
| Historie z celem, procesem, modułem, źródłem potrzeby i scenariuszem | 15 z 15. Źródła podano w [zestawieniu](02_wymagania.md#zestawienie), a przypadki graniczne w [rozdziale 6.1](#zrodla-fr). |
| Historie według MoSCoW | 15. Must Have 9, Should Have 3, Could Have 3. |
| Historie ze scenariuszem i [oceną INVEST](02_wymagania.md#ocena-invest) | 15 z 15. Łącznie 38 scenariuszy, w tym 6 dla Should Have i Could Have. |
| Historie Must Have zależne od Should Have lub Could Have | 0 z 9. [Zakres Must Have](02_wymagania.md#zakres-bez-funkcji-dodatkowych) opisuje przebieg bez funkcji dodatkowych. |
| Moduły z opisanym wynikiem | 6 z 6 |
| Wyłączenia powiązane z co najmniej jednym modułem | 5 z 5 |
| Historie Must Have z modułem, scenariuszem powodzenia i przypadkiem negatywnym | 9 z 9. Łącznie 18 scenariuszy podstawowych i 14 dodatkowych. |
| Historie Must Have ujęte na diagramach procesów | 9 z 9. [PROC-01](#powiazania-proc-01), [PROC-02](#powiazania-proc-02) i [PROC-03](#powiazania-proc-03). Wspólne wymagania liczymy raz. |
| Reguły biznesowe powiązane z wymaganiami | 6 z 6. Propozycje wymagają potwierdzenia. |
| Historie Must Have powiązane ze szkicem architektury | 9 z 9. [Powiązania robocze](#powiazania-architektury) obejmują Web, API i bazę. |
| Procesy z diagramem sekwencji | 3 z 3. [Sekwencje](#powiazania-sekwencji) obejmują płatność, kontrolę dostępu i publikację oferty. |
| Historie Must Have z kontraktem API | [9 z 9](#powiazania-dane-api). Każda ma operację, dane i przypadki weryfikacji. |
| Operacje API powiązane z wymaganiem Must Have | [12 z 12](04_dane_i_logika.md#kontrakty-api). API-10 uzupełnia logowanie, API-11 rozliczenie płatności, a API-12 kontrolę trwającego seansu. |
| Operacje przypisane do komponentów API | [12 z 12](#komponenty-api) w sześciu modułach jednego API. |
| Operacje API z decyzją dla każdej roli i przypadkiem odmowy | [12 z 12](05_bezpieczenstwo_eksploatacja.md#rbac). Łącznie 36 decyzji dla trzech ról. [Uprawnienie operatora](05_bezpieczenstwo_eksploatacja.md#operator-api-11) opisano osobno. |
| NFR z progiem, modułem, celem, procesem i procedurą weryfikacji | [8 z 8](#powiazania-nfr) w pięciu charakterystykach. Pomiary zaplanowano na część 2. |
| NFR powiązane ze szkicem architektury | 8 z 8. [Powiązania robocze](#powiazania-architektury) służą do dyskusji o projekcie. Potwierdzenie rozwiązań i pomiary pozostają do wykonania. |
| Encje ERD-01 ze słownikiem i powiązaniem z wymaganiem | 8 z 8. [Powiązania danych](#powiazania-ri) obejmują 9 z 9 historii Must Have. |
| Reguły integralności z powiązaniem do RB i scenariusza | 6 z 6. [RI-01–06](04_dane_i_logika.md#reguly-integralnosci) opisują proponowane mechanizmy. |
| Elementy architektury bez powiązania z wymaganiem | Pełna kontrola po opracowaniu rozdziałów 3 i 4. |

Powiązania modułów z wyłączeniami opisują zakres MVP. Przy obliczaniu pokrycia wymagań uwzględnimy wyłącznie powiązania z konkretnymi elementami projektu.
