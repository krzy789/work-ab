# REZ-101: Tygodniowa liczba rezerwacji sal (wersja zweryfikowana z kodem, bez LSP)

Status: szkic zweryfikowany z kodem; jedna decyzja do podjęcia (test e2e), patrz „Ryzyka”.

Podstawa: `.plans/REZ-101.md` i `.plans/REZ-101-changes.md`, sprawdzone z kodem w `api/`, `web/` i `../rezerwo-e2e/`.
LSP nie był używany. Sygnatur z `Rezerwo.Finance.Weeks.dll` nie da się w ten sposób potwierdzić.

## Zakres

- Zwracaj `weekly_booking_count` (`int`) dla każdej sali z `GET /rooms` (`RoomsController.List`).
- Typ `Room` (`api/src/Rezerwo.Api/Rooms/RoomModels.cs`) jest używany tylko przez `RoomsController.List`, więc nowe pole w `Room` nie zmienia innych tras. `AdminRoomsController` zwraca typy anonimowe, `Availability` zwraca `object`.
- JSON: domyślna polityka camelCase w ASP.NET Core zmienia tylko pierwszą literę, więc `weekly_booking_count` zostanie bez zmian, tak jak obecne pola snake_case.
- Zachowaj filtr `officeId` (SQL) i filtr `equipment` (w pamięci, `StringComparer.OrdinalIgnoreCase`). Licznik dotyczy tylko sal, które przejdą oba filtry. Lista zawiera tylko sale aktywne (`is_active=1`).
- Poza zakresem: UI, wykresy, eksport, inne tygodnie.

## Tydzień finansowy

Tydzień zaczyna się w poniedziałek o 06:00 czasu lokalnego biura (włącznie) i kończy przed 06:00 czasu lokalnego w następny poniedziałek (wyłącznie). Każde biuro liczy w swojej strefie. Rezerwacje potwierdzone liczymy według czasu rozpoczęcia.

Źródło: OpenWiki `workshop`, strona `openwiki/week-policy.md`, sekcja `finance-week`.

Strefy biur pochodzą z `offices.time_zone`: seed ma `Europe/Warsaw` (id 1) i `Europe/Lisbon` (id 2).
Zmiana czasu w UE przypada w niedzielę o 01:00 UTC, więc poniedziałek 06:00 czasu lokalnego nigdy nie jest godziną nieistniejącą ani niejednoznaczną. Tydzień obejmujący zmianę czasu trwa 167 albo 169 godzin.

## Weryfikacja kroków z oryginalnego planu

| Krok w oryginale | Ocena | Uzasadnienie (kod) |
|---|---|---|
| 1. Bieżący czas z `TimeProvider` | OK | `TimeProvider` jest singletonem w `Program.cs:10`; `ApiFactory` podmienia go na `FakeTimeProvider` (`ApiFactory.cs:26-27`). `RoomsController` dziś przyjmuje tylko `Db`, więc trzeba dodać parametr konstruktora. |
| 2. `FinanceWeek.LocalDay(now, zone)` „zwraca chwilę w UTC typu `DateTime`” | **Niepotwierdzone, raczej błędne** | Jedyne użycie jest w `RoomsController.cs:61-62`: wynik `LocalDay(DateTimeOffset, TimeZoneInfo)` trafia do `FollowingMidnightUtc(day, zone)`, a ten zwraca wartość z `.UtcDateTime` (czyli `DateTimeOffset`). Nazwy wskazują, że `LocalDay` zwraca **dzień lokalny**, a nie chwilę w UTC. W bibliotece nie widać też metody na początek tygodnia o 06:00 (nazwy typów i metod w DLL: `FinanceWeek`, `LocalDay`, `FollowingMidnightUtc`). |
| 3. „Użyj granic bez dodatkowego przeliczania strefy” | **Błędne** | Granice tygodnia są zdefiniowane w czasie lokalnym (pon. 06:00), a kolumna `starts_at_utc` jest w UTC. Przeliczenie lokalnie → UTC jest konieczne, inaczej Warszawa przesunie się o 1–2 h, a Lizbona o 0–1 h. |
| 4. Liczenie potwierdzonych po `starts_at_utc` | OK, z doprecyzowaniem | `status` przyjmuje wartości `'confirmed'` i `'cancelled'`. `starts_at_utc` jest typu `TEXT`. Parametry podawaj jako `DateTime` z `Kind=Utc`, tak jak w `Availability` i w seedzie, żeby format tekstu się zgadzał i porównanie leksykograficzne działało. Warunek: `starts_at_utc >= @start AND starts_at_utc < @end`. Rezerwacja, która tylko nachodzi na tydzień, wypada sama, bo liczy się jej start. Indeks `ix_bookings_room_time(room_id, starts_at_utc, …)` obsłuży ten warunek. |
| 5. Sale bez rezerwacji → 0 | OK | Licznik ze słownika `room_id → count` z domyślną wartością 0 albo `LEFT JOIN` z `COUNT(b.id)`. |
| 6. Mapowanie na `Room` w `List` | OK | Dopisz argument w `new Room(...)` (`RoomsController.cs:35`). |
| Strefa biura przez projekcję `RoomRow` | OK, z uwagą | `RoomRow` to rekord pozycyjny z modyfikatorem `file`. Dapper mapuje kolumny na parametry konstruktora, więc nowa kolumna (`time_zone` z `JOIN offices`) wymaga nowego parametru o tej samej nazwie. |
| Nie używać `OccupancyWindow` | OK | `OccupancyWindow.ForOffice` liczy od poniedziałku 00:00 czasu lokalnego, nie od 06:00 (`OccupancyWindow.cs:7-11`). |

## Poprawione kroki implementacji

1. Wstrzyknij `TimeProvider` do `RoomsController` (`RoomsController(Db db, TimeProvider time)`). Pobierz `now = time.GetUtcNow()`.
2. Dodaj czystą funkcję wyznaczającą tydzień finansowy biura, analogiczną do `OccupancyWindow.ForOffice`, np. `FinanceWeekWindow.ForOffice(DateTimeOffset now, TimeZoneInfo zone) -> (DateTimeOffset Start, DateTimeOffset End)` w `api/src/Rezerwo.Api/Rooms/`:
   - `local = TimeZoneInfo.ConvertTime(now, zone)`;
   - `start = local.Date` cofnięty do poniedziałku, plus 6 godzin; jeśli `local < start`, to `start -= 7 dni`;
   - `end = start + 7 dni` (w czasie lokalnym, nie +168 h w UTC);
   - zwróć `TimeZoneInfo.ConvertTimeToUtc(start, zone)` i `TimeZoneInfo.ConvertTimeToUtc(end, zone)`.
   Nie używaj `FinanceWeek.LocalDay`, dopóki jego sygnatura i semantyka nie zostaną potwierdzone (wymaga LSP albo dekompilacji). Funkcja da się przetestować jednostkowo, tak jak `OccupancyWindowTests`.
3. W `List` dołącz strefę biura do `RoomRow` (`JOIN offices o ON o.id = rooms.office_id`, kolumna `o.time_zone`). Wyznacz okno dla każdej unikalnej strefy (w praktyce 1–2 biura).
4. Policz rezerwacje dla każdego biura jednym zapytaniem, np.:
   `SELECT room_id, COUNT(*) FROM bookings WHERE status='confirmed' AND room_id IN @ids AND starts_at_utc >= @start AND starts_at_utc < @end GROUP BY room_id`.
   `start` i `end` przekaż jako `.UtcDateTime`.
5. Zmapuj wynik do `Room` z `weekly_booking_count = counts.GetValueOrDefault(id)`.
6. Dodaj `int weekly_booking_count` jako ostatni parametr `Room`.

## Testy

### Pułapki znalezione w kodzie

- **Seed zależy od zegara.** `SeedAsync` uruchamia się przy starcie aplikacji (pierwsze `CreateClient`) z `Clock` ustawionym domyślnie na `2026-12-01T09:00Z` (wtorek). Seed tworzy 20 potwierdzonych rezerwacji od `now.Date + 1` do `+5 dni` dla sal 1–5, czyli 2–6 grudnia: wszystkie wpadają w tydzień domyślnego zegara. Historyczne rezerwacje są z poprzedniego miesiąca (1–14 listopada 2026).
  → Najpierw utwórz klienta (żeby seed przeszedł z domyślną datą), **potem** cofnij zegar przez `Clock.AdjustTime(...)`, np. na `2026-11-25T12:00Z` (środa). Tydzień 23–30 listopada jest wtedy wolny od danych z seeda. `AdjustTime` pozwala cofać czas, a `SetUtcNow` nie.
- **Rezerwacji granicznych nie da się utworzyć przez `POST /bookings`.** `BookingService` odrzuca rezerwacje zaczynające się wcześniej niż 30 minut od teraz (`BookingService.cs:113`), a biura działają w godzinach 08:00–20:00. Rezerwacje na pon. 06:00 lokalnie, rezerwacje anulowane i rezerwacje zaczęte przed tygodniem wstaw bezpośrednio przez SQL, korzystając z `app.Services.GetRequiredService<Db>()`, z `DateTime` `Kind=Utc`, tak jak `SqliteExtensions.InsertBooking`. Baza jest odizolowana dla każdej instancji `ApiFactory`.
- W testach nie ma jeszcze helpera do wstawiania rezerwacji ani użycia `AdjustTime`. Trzeba je dodać w nowym pliku testów.

### Konkretne chwile (zegar `2026-11-25T12:00Z`)

| Biuro | Początek tygodnia (UTC) | Koniec tygodnia (UTC, wyłącznie) |
|---|---|---|
| Warszawa (CET, UTC+1) | `2026-11-23T05:00Z` | `2026-11-30T05:00Z` |
| Lizbona (WET, UTC+0) | `2026-11-23T06:00Z` | `2026-11-30T06:00Z` |

Przypadki do wstawienia, przykładowo sala 1 (Wisła, WAW) i sala 7 (Tejo, LIS):
- start dokładnie na początku tygodnia → liczona;
- start dokładnie na końcu tygodnia → nieliczona;
- start 1 minutę przed początkiem tygodnia, koniec po nim (rezerwacja nachodząca) → nieliczona;
- anulowana w środku tygodnia → nieliczona;
- `2026-11-23T05:30Z`: dla Warszawy w tygodniu, dla Lizbony przed tygodniem. To sprawdza, że jeden stały zegar daje osobne granice dla każdego biura.

Opcjonalnie drugi przypadek zegara: `2026-11-30T05:30Z`. W Warszawie zaczął się już nowy tydzień, w Lizbonie trwa jeszcze poprzedni.

### Kryteria akceptacji

- `ApiFactory.Clock` i dane wstawione bezpośrednio do odizolowanej bazy SQLite.
- Odpowiedź HTTP sprawdzana jako `JsonElement`, bez nowego typu odpowiedzi w C# (jak w `HttpSmokeTests`).
- Dokładne identyfikatory i liczniki: `GET /rooms` zwraca sale 1, 2, 3, 4, 5, 7, 8, 9 (sala 6 jest nieaktywna). Sale bez rezerwacji mają `0`.
- `officeId=2` zwraca tylko sale 7, 8, 9 z poprawnymi licznikami. `equipment=TABLICA` (wielkie litery) zwraca sale 1, 2, 3, 8 z licznikami.
- Tylko `GET /rooms` ma `weekly_booking_count`. Sprawdź, że `GET /rooms/{id}/availability` i `GET /offices` go nie mają.
- Opcjonalnie test jednostkowy `FinanceWeekWindow.ForOffice` dla granic i tygodnia ze zmianą czasu (np. 23–30 marca 2026 w Warszawie: 167 h).

## Lista zmian w plikach

- `api/src/Rezerwo.Api/Rooms/RoomsController.cs`: `TimeProvider` w konstruktorze, `JOIN offices` i `time_zone` w `RoomRow`, zapytanie liczące, mapowanie.
- `api/src/Rezerwo.Api/Rooms/RoomModels.cs`: `int weekly_booking_count` w `Room`.
- `api/src/Rezerwo.Api/Rooms/FinanceWeekWindow.cs` (nowy): granice tygodnia finansowego. Alternatywnie metoda prywatna w kontrolerze, ale wtedy bez testu jednostkowego.
- `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs` (nowy): testy HTTP opisane wyżej.
- `api/tests/Rezerwo.Api.Tests/FinanceWeekWindowTests.cs` (nowy, opcjonalny): testy jednostkowe granic.

## Ryzyka i decyzje do podjęcia

1. **Test e2e zablokuje zmianę.** `../rezerwo-e2e/tests/api-rooms.spec.ts` sprawdza dokładny zestaw kluczy sali z `GET /rooms` (7 pól). Po dodaniu `weekly_booking_count` test nie przejdzie. Potrzebna decyzja: zaktualizować kontrakt w e2e (zmiana poza `rezerwo-app`) albo zmienić sposób dostarczenia pola. Oryginalny plan tego nie uwzględnia.
2. `web/packages/api-client` (`ApiRoom`, `mapRoom`) ignoruje nieznane pola, więc frontend się nie zepsuje. Pokazanie licznika w UI jest poza zakresem.
3. `FinanceWeek.LocalDay` / `FollowingMidnightUtc`: nie potwierdziłem semantyki bez LSP. Jeśli zespół wymaga użycia biblioteki finansowej, zweryfikuj sygnatury przez `csharp-definition` przed implementacją.
4. Wydajność: jedno zapytanie zliczające na biuro. Przy dwóch biurach to pomijalne.
