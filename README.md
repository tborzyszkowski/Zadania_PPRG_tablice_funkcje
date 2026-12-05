# Lab 03: Tablice oraz funkcje i procedury w C#

| Parametr | Szczegóły |
| --- | --- |
| **Termin oddania** | `[20.12.2026, godz. 23:00]` |
| **Suma punktów** | 20 pkt |
| **Język / Platforma** | C# (.NET 8+) |
| **Wymagane środowisko** | Visual Studio 2022 / VS Code (z C# Dev Kit) / JetBrains Rider |

---

### Zasady terminowości

Przekroczenie terminu o $n$ zajęć (lub tygodni) wiąże się ze zmniejszeniem maksymalnej liczby punktów zdobytych za zadanie według wzoru:

$$\text{Punkty końcowe} = \frac{\text{Punkty uzyskane}}{2^n}$$

---

## Wymagania techniczne i środowiskowe

1. **Struktura projektu**: Zadania należy zrealizować w ramach jednego rozwiązania (Solucji / Solution) zawierającego 3 osobne projekty konsolowe lub jednego projektu z menu wyboru zadania. Zadania rozwijają tekstową grę turową RPG **„Walka z potworem”** z poprzednich laboratoriów.
2. **Standardy C# i ograniczenia**:
- Stosuj właściwe konwencje nazewnictwa C# (`camelCase` dla zmiennych lokalnych i parametrów, `PascalCase` dla metod i klas).
- Do przechowywania zbiorów danych używaj wyłącznie **tablic** (`T[]`, `T[,]`). W tym laboratorium **nie korzystaj** z kolekcji generycznych (`List<T>`, `Dictionary<K, V>`) ani z metod LINQ (`Sum()`, `Max()`, `Average()` itp.) — celem jest samodzielna implementacja operacji na tablicach.
- Wydzielaj logikę do statycznych metod (`static`) w klasie `Program` (lub osobnej klasie pomocniczej). Metoda `Main` powinna być krótka i czytelna.
- Do walidacji danych wejściowych nadal używaj `int.TryParse(...)`, a do losowania jedną instancję klasy `Random` przekazywaną jako parametr.
3. **Funkcjonalność IDE**: Wykorzystaj narzędzia debugowania w wybranym środowisku:
- Przetestuj wywołania metod za pomocą kroków **Step Over** (`F10`) oraz **Step Into** (`F11`), obserwując stos wywołań (*Call Stack*) oraz zawartość tablic 1D i 2D w oknach *Locals* / *Watch*.

---

## Zadanie 1: Refaktoryzacja walki i dziennik obrażeń [4 pkt]

Przebuduj prostą walkę z Lab 02 tak, aby rozdzielić jej logikę na czytelne funkcje i procedury. Dodatkowo zapisuj historię obrażeń zadawanych przez gracza w tablicy jednowymiarowej i wyliczaj na jej podstawie statystyki po walce.

### Wymagania:

1. Wydziel kluczowe elementy walki do osobnych metod `static`:
- `WczytajLiczbe(string komunikat, int min, int max)` — funkcja zwracająca poprawną liczbę całkowitą z zadanego zakresu (z wewnętrzną pętlą `do-while` i `int.TryParse`).
- `WylosujObrazenia(int min, int max, Random rng)` — funkcja zwracająca losowe obrażenia.
- `WyswietlStanWalki(int hpGracza, int hpPotwora, int numerTury)` — procedura (`void`) prezentująca bieżący stan walki.
2. Utwórz tablicę jednowymiarową `int[] historiaObrazen` o stałym rozmiarze (np. 30 elementów) oraz licznik `liczbaTur`. W każdej turze zapisuj obrażenia zadane potworowi w kolejnym elemencie tablicy.
3. Napisz trzy funkcje analityczne przyjmujące tablicę obrażeń oraz liczbę rozegranych tur:
- `ObliczSumeObrazen(int[] obrazenia, int liczbaTur)` — zwraca `int` (łączne obrażenia).
- `ZnajdzMaksymalneUderzenie(int[] obrazenia, int liczbaTur)` — zwraca `int` (najwyższe trafienie).
- `ObliczSrednieObrazenia(int[] obrazenia, int liczbaTur)` — zwraca `double` (średnie obrażenia na turę).
4. Po zakończeniu walki wypisz dziennik wszystkich trafień (od tury 1 do `liczbaTur`, bez wypisywania niewykorzystanych zer z końca tablicy) oraz wyniki z powyższych trzech funkcji.

### Uwagi dotyczące jakości kodu

- Nie przechowuj danych walki w polach statycznych dostępnych globalnie — przekazuj potrzebne wartości przez parametry metod.
- Zabezpiecz zapis do tablicy przed przekroczeniem jej rozmiaru (`liczbaTur < historiaObrazen.Length`), a w funkcji obliczającej średnią obsłuż przypadek `liczbaTur == 0`, aby uniknąć dzielenia przez zero.
- Zwróć uwagę na dzielenie całkowitoliczbowe w C# — w `ObliczSrednieObrazenia` zadbaj o rzutowanie na `double`, aby wynik nie tracił części ułamkowej.
- Przetestuj przypadek bardzo krótkiej walki (1–2 tury), długiej walki oraz sytuację, w której gracz ginie przed zadaniem dużych obrażeń. W debugerze wejdź do jednej z metod analitycznych (`Step Into`) i sprawdź przekazaną tablicę.

---

## Zadanie 2: Bestiariusz i plecak bohatera [6 pkt]

Rozbuduj grę o katalog potworów oparty na tablicach równoległych oraz system ekwipunku. Gracz ma możliwość korzystania z przedmiotów podczas walki i zdobywania łupów po zwycięstwie.

### Wymagania:

1. Zdefiniuj **Bestiariusz** zawierający co najmniej 4 różne potwory (np. Goblin, Szkielet, Ork, Troll) przy użyciu tablic równoległych (ten sam indeks `i` opisuje różne cechy tego samego potwora):
- `string[] nazwyPotworow`
- `int[] hpPotworow`
- `int[] minObrazeniaPotworow`
- `int[] maxObrazeniaPotworow`
2. Zaimplementuj **Plecak** jako tablicę `string[] plecak` o pojemności 5 miejsc (puste miejsce reprezentuj pustym napisem `""` lub `null`). Wypełnij plecak na start 2–3 przedmiotami (np. `"Mikstura zdrowia"`, `"Osełka"`, `"Mikstura zdrowia"`).
3. Zaimplementuj metody operujące na plecaku:
- `WyswietlPlecak(string[] plecak)` — procedura wypisująca zawartość plecaka (wykorzystaj pętlę `foreach` lub `for` z czytelnym oznaczeniem pustych miejsc).
- `DodajPrzedmiot(string[] plecak, string przedmiot)` — funkcja zwracająca `bool` (`true`, jeśli znaleziono wolne miejsce i dodano przedmiot; `false`, jeśli plecak jest pełny).
- `ZnajdzPrzedmiot(string[] plecak, string nazwa, out int indeks)` — funkcja wyszukująca pierwszy pasujący przedmiot; zwraca `true`/`false`, a pozycję w tablicy przekazuje przez parametr `out` (lub `-1`, gdy nie znaleziono).
- `UzyjPrzedmiotu(string[] plecak, int indeks, ref int hpGracza, ref int bonusAtaku, int maxHp = 100)` — funkcja zwracająca `bool`, która realizuje efekt przedmiotu (np. `"Mikstura zdrowia"` leczy o 25 HP bez przekraczania `maxHp`, `"Osełka"` zwiększa `bonusAtaku` o 5), usuwa przedmiot z tablicy i zwraca `false`, jeśli wskazano puste miejsce lub błędny indeks.
4. Wylosuj przeciwnika z bestiariusza i przeprowadź walkę z menu z Lab 02, zastępując stały limit mikstur opcją `[2] Otwórz plecak i użyj przedmiotu`. Po wygranej walce wylosuj łup i spróbuj dodać go do plecaka metodą `DodajPrzedmiot`.

### Uwagi dotyczące jakości kodu

- Pamiętaj, że tablica w C# jest typem referencyjnym — modyfikacja elementu `plecak[indeks] = ""` wewnątrz metody zmienia oryginalną tablicę bez potrzeby używania `ref` dla samej tablicy.
- Słowo kluczowe `ref` stosuj tam, gdzie metoda modyfikuje istniejącą zmienną typu prostego (`hpGracza`, `bonusAtaku`), a `out` tam, gdzie metoda zwraca dodatkową informację wyjściową (`indeks`).
- Wykorzystaj parametr opcjonalny z wartością domyślną (`int maxHp = 100`) i sprawdź, jak zachowuje się wywołanie metody z jego podaniem oraz bez niego.
- Sprawdź spójność rozmiarów tablic równoległych bestiariusza. Przetestuj dodawanie przedmiotu do pełnego plecaka, użycie pustego slotu, leczenie przy pełnym HP oraz wyszukiwanie nieistniejącego przedmiotu.

---

## Zadanie 3: Mapa lochu 2D i eksploracja komnat [10 pkt]

Zastąp liniową serię walk z Lab 02 dwuwymiarową mapą lochu, po której bohater może się poruszać, walczyć z napotkanymi potworami, zbierać skarby i szukać wyjścia.

### Wymagania:

1. Reprezentuj loch jako tablicę dwuwymiarową `char[,] mapa` o wymiarach co najmniej `6x6`. Przygotuj metodę `WygenerujMape(...)` (zwracającą `char[,]` lub wypełniającą przekazaną tablicę), która umieszcza na planszy:
- `'#'` — ściany (w tym obramowanie lub przeszkody wewnątrz),
- `'.'` — puste pola,
- `'G'` — pozycję startową gracza,
- `'P'` — co najmniej 3 potwory,
- `'S'` — co najmniej 2 skrzynie ze skarbami,
- `'W'` — wyjście z lochu.
2. Napisz procedurę `WyswietlMape(char[,] mapa)` wypisującą planszę w konsoli z użyciem zagnieżdżonych pętli `for` oraz metod `mapa.GetLength(0)` i `mapa.GetLength(1)`.
3. Napisz funkcję `PoliczPola(char[,] mapa, char symbol)` zliczającą wystąpienia podanego znaku na mapie (wykorzystaj ją m.in. do sprawdzenia, ile potworów zostało jeszcze w lochu).
4. Zaimplementuj funkcję ruchu `SprobujPrzesunacGracza(char[,] mapa, ref int graczW, ref int graczK, char kierunek, out char napotkanePole)`:
- Obsługuje klawisze `W` (góra), `S` (dół), `A` (lewo), `D` (prawo) niezależnie od wielkości liter.
- Sprawdza, czy nowe współrzędne mieszczą się w granicach tablicy oraz czy docelowe pole nie jest ścianą `'#'`. Jeśli ruch jest zablokowany, zwraca `false` i nie zmienia pozycji gracza.
- W przeciwnym razie zapisuje zawartość docelowego pola do `napotkanePole`, ustawia `'.'` na starej pozycji gracza, wpisuje `'G'` na nowej i aktualizuje `graczW` oraz `graczK`.
5. W głównej pętli gry po każdym udanym ruchu obsłuż zdarzenie w osobnych metodach:
- `'P'` — wywołaj metodę `RozegrajWalke(...)` korzystającą z bestiariusza i plecaka z Zadania 2. Śmierć gracza natychmiast przerywa eksplorację komunikatem **Game Over**.
- `'S'` — wywołaj metodę `OtworzSkrzynie(...)`, która dodaje losowy przedmiot do plecaka lub przywraca część HP.
- `'W'` — wyjście z lochu kończy grę zwycięstwem **tylko wtedy**, gdy `PoliczPola(mapa, 'P') == 0`. W przeciwnym razie wyświetl komunikat, ilu potworów brakuje do otwarcia wyjścia (nie usuwaj symbolu `'W'` z mapy).

### Uwagi dotyczące jakości kodu

- W żadnej pętli operującej na mapie nie wpisuj na sztywno jej wymiarów (np. `6`). Zawsze korzystaj z `GetLength(0)` dla wierszy i `GetLength(1)` dla kolumn.
- Zwróć uwagę na przypadek wejścia na zablokowane wyjście `'W'`: jeśli wyjście jest zamknięte, gracz nie powinien go „nadpisać” i skasować z mapy. Możesz zablokować wejście na `'W'`, dopóki na mapie są potwory, lub przywracać symbol po zejściu z pola.
- Metoda `Main` powinna składać się wyłącznie z inicjalizacji danych gry i zwięzłej pętli sterującej wywołującej kolejne metody.
- Przetestuj próbę wejścia w ścianę i poza krawędź mapy, wpisanie niepoprawnego klawisza, wejście na wyjście przed i po pokonaniu wszystkich potworów oraz śmierć gracza w trakcie walki na mapie.

---

## Uwagi formalne i ocena

1. **Tablice oraz funkcje i procedury**:
- W Zadaniu 1 obowiązkowo użyj tablicy jednowymiarowej oraz co najmniej trzech funkcji analitycznych i metod pomocniczych dla walki.
- W Zadaniu 2 użyj tablic równoległych, pętli `foreach` (lub `for`), parametrów `ref`, `out` oraz parametru z wartością domyślną.
- W Zadaniu 3 użyj tablicy dwuwymiarowej `char[,]`, metod `GetLength(0)` / `GetLength(1)` oraz pełnego podziału programu na procedury i funkcje.
- Zakaz używania `List<T>` oraz LINQ — wszystkie operacje wyszukiwania, zliczania i statystyk należy napisać samodzielnie.

2. **Walidacja wejścia i bezpieczeństwo tablic**:
- Program nie może kończyć się wyjątkami `FormatException`, `IndexOutOfRangeException` ani `NullReferenceException` przy dowolnych danych wpisanych przez użytkownika.
- Brak odporności na błędne dane wejściowe lub wyjście poza zakres tablicy skutkuje obniżeniem oceny z danego zadania o 20%.
