# REZ-101: Tygodniowa liczba rezerwacji sal — plan zweryfikowany z kodem (LSP)

Status: plan zweryfikowany z kodem; jedna decyzja otwarta (kontrakt e2e, patrz „Decyzje do podjęcia”).

Źródła: `tickets/REZ-101.md`, `.plans/REZ-101.md`, `.plans/REZ-101-changes.md`.
Symbole C# sprawdzone poleceniem `csharp-definition` (Docker LSP). Pozostałe ustalenia pochodzą z lektury kodu.
Reguły tygodnia nie weryfikowałem w OpenWiki. Przyjmuję ją bez zmian z planu oryginalnego.

## Zakres

- `GET /rooms` zwraca dla każdej sali pole `weekly_booking_count` (int).
- Sala bez pasujących rezerwacji zostaje na liście z wartością `0`.
- Filtry `officeId` i `equipment` działają jak dotąd. `equipment` porównuje bez rozróżniania wielkości liter (`StringComparer.OrdinalIgnoreCase`).
- Nieaktywne sale nadal są pomijane (`is_active=1` w zapytaniu). Dotyczy to np. sali 6 „Bzura”.
- Pozostałe trasy, UI, wykresy i eksporty są poza zakresem.

## Reguła tygodnia (bez zmian względem planu)

- Początek: poniedziałek 06:00 czasu lokalnego biura, włącznie.
- Koniec: następny poniedziałek 06:00 czasu lokalnego, wyłącznie.
- Jeśli lokalnie jest poniedziałek przed 06:00, obowiązuje tydzień poprzedni.
- Granice liczę w czasie lokalnym, a dopiero potem przeliczam na UTC. Tydzień ma 167 lub 169 h przy zmianie czasu.
- Liczę rezerwacje `status='confirmed'` według `starts_at_utc`. Rezerwacja, która zaczęła się przed tygodniem i tylko na niego nachodzi, nie jest liczona.
- Źródło: OpenWiki `openwiki/week-policy.md`, sekcja `finance-week` (niezweryfikowane w tej sesji).

## Weryfikacja planu z kodem

| Założenie planu | Wynik | Dowód |
|---|---|---|
| `FinanceWeek.LocalDay` zwraca chwilę w UTC (`DateTime`) | **Błędne.** Zwraca lokalny dzień | LSP: `public static DateOnly LocalDay(DateTimeOffset instant, TimeZoneInfo zone)` |
| `FinanceWeek` daje granice tygodnia 06:00 | **Nie potwierdzone** | LSP: `FollowingMidnightUtc(DateOnly, TimeZoneInfo)` → `DateTimeOffset` (północ, nie 06:00); `Bounds(DateOnly date, TimeZoneInfo zone)` ma nieznany typ zwracany i nieznaną semantykę, bo nie jest nigdzie używana i LSP nie pokazał jej definicji. **Nie używać `Bounds` bez sprawdzenia.** |
| `OccupancyWindow.ForOffice` liczy od pn 00:00 | **Potwierdzone.** Nie nadaje się bez zmiany | `api/src/Rezerwo.Api/Rooms/OccupancyWindow.cs:5` |
| `TimeProvider` jest dostępny w DI | **Potwierdzone** | `Program.cs:10` (`TimeProvider.System`); `ApiFactory` podmienia go na `FakeTimeProvider` |
| `RoomsController` ma `TimeProvider` | **Nie ma.** Trzeba dodać | LSP: `RoomsController(Db db)` (primary constructor) |
| `RoomRow` ma strefę biura | **Nie ma.** Trzeba dodać JOIN | `RoomsController.cs:78`; strefa jest w `offices.time_zone` |
| Zmiana `Room` dotyczy tylko `GET /rooms` | **Potwierdzone** | `Room` (LSP: `RoomModels.cs:3`) jest tworzony tylko w `RoomsController.List`; `AdminRoomsController` używa `RoomRequest`, `Availability` zwraca `object` |
| Statusy rezerwacji | Istnieją tylko `confirmed` i `cancelled` | `BookingService.cs:62,172`, seed |
| `ApiFactory.Clock` + `AdjustTime` | **Potwierdzone.** `AdjustTime` pozwala cofnąć zegar, `SetUtcNow` nie | LSP: `FakeTimeProvider.AdjustTime(DateTimeOffset)`; domyślnie `2026-12-01T09:00Z` (wtorek) |
| Testy na „odizolowanych danych” | **Wymaga pracy.** Seed wstawia rezerwacje w bieżącym tygodniu | `SqliteExtensions.SeedAsync` przy starcie hosta tworzy 20 potwierdzonych rezerwacji od `now.Date+1` dla sal 1–5 |
| Dodanie pola nie psuje kontraktu | **Błędne.** Test e2e sprawdza dokładny zestaw kluczy | `../rezerwo-e2e/tests/api-rooms.spec.ts:14`; job `e2e` w `.github/workflows/rooms-ci.yml` |

## Kroki implementacji

1. `RoomModels.cs`: dodaj na końcu `Room` parametr `int weekly_booking_count`. Inne rekordy zostają bez zmian.
2. `RoomsController`: zmień konstruktor na `RoomsController(Db db, TimeProvider time)`.
3. `RoomRow`: dodaj `string time_zone`. Zapytanie w `List` rozszerz o `JOIN offices o ON o.id=r.office_id`.
   - Kolumny w zapytaniu muszą pasować nazwami do parametrów rekordu pozycyjnego (Dapper).
   - Kwalifikuj kolumny `r.`/`o.`, bo `id` i `name` występują w obu tabelach.
4. Granice tygodnia dla każdego biura (helper prywatny albo nowa metoda statyczna obok `OccupancyWindow`, bez zmiany `ForOffice`):
   - `now = time.GetUtcNow()`; `zone = TimeZoneInfo.FindSystemTimeZoneById(time_zone)`.
   - Lokalny dzień: `TimeZoneInfo.ConvertTime(now, zone)`. Można też użyć `FinanceWeek.LocalDay(now, zone)`, który zwraca `DateOnly`, a nie chwilę UTC.
   - Cofnij się do poniedziałku. Jeśli to poniedziałek, a lokalna godzina jest < 06:00, cofnij się o kolejne 7 dni.
   - Start to `poniedziałek 06:00` (`DateTimeKind.Unspecified`), a koniec `start.AddDays(7)`. Oba przelicz przez `TimeZoneInfo.ConvertTimeToUtc(…, zone)`.
   - W Warszawie i Lizbonie zmiana czasu wypada w niedzielę, więc pn 06:00 nigdy nie jest czasem nieistniejącym ani niejednoznacznym.
5. Zliczanie: dla każdego biura z wyniku wykonaj `SELECT room_id, COUNT(*) FROM bookings WHERE status='confirmed' AND starts_at_utc >= @start AND starts_at_utc < @end AND room_id IN @ids GROUP BY room_id`.
   - Parametry przekazuj jako `.UtcDateTime`, tak jak w `Availability`, żeby format TEXT był zgodny z zapisanym.
6. Mapowanie: `weekly_booking_count = counts.GetValueOrDefault(id)`, więc brak wiersza daje `0`. Filtrowanie `equipment` zostaje w pamięci, jak dziś.

## Testy — `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Przygotowanie:
- `using var app = new ApiFactory();`.
- `app.Clock.AdjustTime(...)` ustaw na chwilę wcześniejszą niż `2026-12-01T09:00Z`. Wywołaj to **przed** pierwszym `CreateClient()`, bo seed bierze czas z zegara przy starcie hosta.
- Po `CreateClient()` usuń seedowane rezerwacje z `bookings` przez `app.Services.GetRequiredService<Db>().Open()`. Wstaw własne rezerwacje (`room_id`, `organizer_id`, `cost_center_id` istnieją w seedzie).
- Odpowiedź czytaj jako `JsonElement[]`, bez nowego typu C# (wzorzec z `HttpSmokeTests`).

Przypadki:
- Warszawa (biuro 1) i Lizbona (biuro 2). Jedna chwila zegara wypada wewnątrz tygodnia obu biur, a granice w UTC różnią się o 1 h.
- Rezerwacja dokładnie na pn 06:00 lokalnie jest liczona. Rezerwacja na następny pn 06:00 lokalnie nie jest liczona.
- Rezerwacja na pn 05:59 lokalnie nie jest liczona.
- Rezerwacja, która zaczęła się przed startem tygodnia i kończy się w jego trakcie, nie jest liczona.
- Rezerwacja `cancelled` w tygodniu nie jest liczona.
- Sala bez rezerwacji ma `weekly_booking_count == 0` i jest na liście.
- `?officeId=2` i `?equipment=TABLICA`: dokładne zestawy `id` i liczników.
- Lokalnie przed pn 06:00 (np. pn 05:30) liczy się tydzień poprzedni.
- `GET /rooms/{id}/availability` nie zawiera nowego pola.

## Pliki

- `api/src/Rezerwo.Api/Rooms/RoomModels.cs`: pole w `Room`.
- `api/src/Rezerwo.Api/Rooms/RoomsController.cs`: `TimeProvider`, JOIN strefy, granice, zliczanie.
- `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`: nowy plik.
- `../rezerwo-e2e/tests/api-rooms.spec.ts`: dopisz `"weekly_booking_count"` do listy kluczy (patrz decyzja niżej).
- `web/packages/api-client`: bez zmian. `ApiRoom` ignoruje dodatkowe pola, a UI jest poza zakresem.

## Decyzje do podjęcia

- **Kontrakt e2e.** `api-rooms.spec.ts` wymaga dokładnie siedmiu kluczy, więc nowe pole wywali job `e2e` w Rooms CI. Instrukcja warsztatu mówi „zmieniaj wyłącznie kod aplikacji”. Trzeba zdecydować, czy aktualizacja tego spec mieści się w zakresie REZ-101. Rekomendacja: tak, bo to celowa zmiana kontraktu, a nie ukrywanie regresji.
- **`FinanceWeek.Bounds`.** Nie używać, dopóki ktoś nie potwierdzi jej semantyki (00:00 czy 06:00, typ zwracany).

## Weryfikacja przed oddaniem

- `./check.sh api`.
- Rooms CI (job `e2e`) na PR.
