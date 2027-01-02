# Załącznik C. Makiety interfejsu

Oba ekrany przedstawiają konto [klienta](../02_wymagania.md#act-02). Dane są przykładowe. Pliki SVG są jednocześnie źródłami makiet. Tekst i grupy elementów można edytować w edytorze wektorowym.

| ID i plik | Ekran | Aktor | Wymagania | Proces i sekwencja |
|---|---|---|---|---|
| [UI-01](ui-01-oferta.svg) | Oferta i cena | ACT-02 | [FR-03](../02_wymagania.md#fr-03) | [PROC-01](../02_wymagania.md#proc-01) · [SEQ-01](../04_dane_i_logika.md#seq-01) |
| [UI-02](ui-02-wypozyczenia.svg) | Moje wypożyczenia | ACT-02 | [FR-05](../02_wymagania.md#fr-05), [FR-08](../02_wymagania.md#fr-08), [FR-09](../02_wymagania.md#fr-09) | [PROC-01](../02_wymagania.md#proc-01) · [SEQ-01](../04_dane_i_logika.md#seq-01) oraz [PROC-02](../02_wymagania.md#proc-02) · [SEQ-02](../04_dane_i_logika.md#seq-02) |

**Inne pliki w tym katalogu (obowiązkowe przed sesją odbiorczą):**

- `prezentacja.pdf` — prezentacja na obronę (sesja odbiorcza w BBB); w razie awarii łącza prowadzący wyświetli ją z repozytorium.
- `protokol_odbioru.md` — protokół zdawczo-odbiorczy (wzór `S10_protokol_zdawczo_odbiorczy.md`), dodany osobnym PR z gałęzi `docs/protokol-odbioru`; akceptowany na sesji odbiorczej przez *Approve* PM i *Approve* + scalenie przez prowadzącego.

<a name="ui-01"></a>

## UI-01. Oferta i cena

![Północny brzeg za 12,00 zł. Zamówienie poprzedza płatność.](ui-01-oferta.svg)

- **Brak oferty.** Jeśli film nie jest już dostępny, zamiast przycisku zamówienia klient widzi komunikat i odsyłacz do katalogu.
- **Zmiana ceny.** Po konflikcie warunków w [API-03](../04_dane_i_logika.md#api-03) klient wraca do aktualnej oferty. Nowa cena wymaga ponownego potwierdzenia.
- **Po wybraniu „Zamawiam za 12,00 zł”.** Klient widzi podsumowanie jednego nieopłaconego zamówienia z tytułem i kwotą. [Płatność](../04_dane_i_logika.md#api-04) to osobny krok. Dopiero jej potwierdzenie daje prawo do filmu.

<div style="page-break-after: always;"></div>

<a name="ui-02"></a>

## UI-02. Moje wypożyczenia

![A ma jeszcze 2 godziny, C bez dostępu, D przed aktywacją. Poniżej wygaśnięcie, pusta lista i błąd.](ui-02-wypozyczenia.svg)

W [historii](../04_dane_i_logika.md#api-09) widać tylko własne zamówienia z [GWT-17](../02_wymagania.md#gwt-17). Poniżej pokazano trzy osobne warianty.

- **D.** Do pierwszej zgody [API-05](../04_dane_i_logika.md#api-05) brak terminu i licznika. Odmowa przed aktywacją nie uruchamia odliczania.
- **A.** Pierwsza zgoda 5 stycznia 2027 o 20:00 UTC rozpoczyna 72 godziny dostępu. Wznowienie nie zmienia terminu. Od 8 stycznia o 20:00 UTC przycisk znika i system odmawia dostępu.
- **C.** Odrzucona lub niepotwierdzona płatność nie daje prawa do filmu. Brak przycisku i terminu.
- **Pusta lista** prowadzi do katalogu. Po błędzie „Spróbuj ponownie” ponawia tylko odczyt historii.

[Kontrola ekranów w macierzy](../06_macierz_sledzenia.md#powiazania-ui) · [Dokument zbiorczy](../00_zwarty_dokument.md)
