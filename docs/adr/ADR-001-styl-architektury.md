# ADR-001 — Styl architektury API dla MVP

| Pole | Wartość |
|---|---|
| Status | **Proponowana** |
| Data | Data przyjęcia do ustalenia |
| Autor etapu | Nazar Honcharuk |
| Planowany recenzent | Ivan Karabut |
| Powiązania | [FR-03–05, FR-07–09](../02_wymagania.md#zestawienie), [NFR-01–06](../02_wymagania.md#jakosc), [OGR-01](../01_karta_projektu.md#ogr-01) |

## Kontekst

Backend obsługuje sześć modułów MVP oraz dwie integracje. Stan zamówienia i prawo do filmu muszą być spójne po potwierdzeniu płatności. Dla pierwszej zgody i równoczesnych prób odtworzenia potrzeba jednej wiążącej granicy 72 godzin. API musi ograniczać dostęp do własnych zasobów klienta oraz oddzielać uprawnienia redakcji.

## Rozważane warianty

| Kryterium | A — Monolit modułowy | B — Oddzielne usługi |
|---|---|---|
| Spójność zapłaty i prawa (FR-03–04) | Wynik operatora, stan zamówienia i przyznanie prawa mogą zostać zapisane w jednej lokalnej transakcji. | Jeśli dane należą do oddzielnych usług, trzeba koordynować ich aktualizację, obsługiwać ponowienia i wykrywać rozbieżności. |
| Odtwarzanie (FR-05, FR-08, NFR-02) | Ścieżka decyzji może korzystać z lokalnych wywołań i krótkiej transakcji. Skalowanie dotyczy całego API. | Usługę dostępu można skalować oddzielnie. Wywołania sieciowe na ścieżce decyzji zwiększają jej opóźnienie i zależności. |
| Dostępność i odtwarzanie (NFR-03–04) | Jeden backend i jedna baza upraszczają wdrożenie i odtworzenie spójnego stanu. Awaria może objąć wszystkie funkcje API. | Niezależne wdrożenia i możliwość izolacji części awarii. Więcej punktów monitorowania, kopii i zależności do sprawdzenia po odtworzeniu. |
| Uprawnienia i koszty (FR-07, FR-09, NFR-05–06) | Wspólne reguły autoryzacji i mniej elementów do utrzymania. Granic modułów trzeba pilnować w kodzie. | Własne cykle zmian usług, ale więcej wdrożeń, konfiguracji i kontroli dostępu między usługami. |

## Propozycja

Dla MVP proponujemy **monolit modułowy**, osobną aplikację Web i jedną relacyjną bazę danych. Widoki przedstawiono w [C4-01](../03_architektura.md#c4-01) i [C4-02](../03_architektura.md#c4-02).

Proponujemy rozdzielić transakcję przyznania prawa po zapłacie od transakcji pierwszej zgody na odtworzenie. Pierwsza zapisuje potwierdzenie i prawo, druga zapisuje początek i koniec dostępu oraz rezerwuje miejsce, jeśli zostanie przyjęty limit seansów. Żądań do zewnętrznych usług nie należy wykonywać wewnątrz otwartej transakcji bazy. Granice zapisu i obsługa powtórzeń wymagają dopracowania w projekcie danych i kontraktach integracji.

## Konsekwencje i warunki ponownej oceny

- Jeden backend upraszcza wdrażanie oraz kontrolę spójności. Ceną są wspólny cykl wydawniczy, skalowanie całego API i większy zasięg awarii tej aplikacji.
- Pilnujemy granic modułów i sprawdzamy ścieżkę decyzji o odtworzeniu, odczyt wyłącznie własnej historii oraz odtworzenie bazy w warunkach opisanych przez [NFR](../02_wymagania.md#jakosc).
- Przed przyjęciem decyzji trzeba uzgodnić profil obciążenia, progi NFR, hosting, stos, tożsamość i kontrakty obu integracji. Do oddzielnych usług wrócimy, gdy pomiary albo wymagania dotyczące izolacji awarii uzasadnią niezależne skalowanie lub wdrażanie.
