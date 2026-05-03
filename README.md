# Dokumentacja Projektu: Kółko i krzyżyk, warcaby, pliki svg
## 1. Opis programu
Aplikacja napisana w języku C++ jest systemem do obsługi gier planszowych (kółko i krzyżyk oraz warcaby). Wykorzystany został format SVG (Scalable Vector Graphics). Program umożliwia rozgrywkę w kółko i krzyżyk oraz warcaby, oferując podgląd graficzny w czasie rzeczywistym poprzez przeglądarkę internetową.

## 2. Funkcjonalności

### 2.1. Podstawowa obsługa SVG (Etap 1)
* Generowanie poprawnych strukturalnie plików SVG.
* Tworzenie kształtów podstawowych: prostokątów (<rect>), okręgów (<circle>) oraz linii (<line>).
* Możliwość definiowania przez użytkownika współrzędnych, rozmiarów oraz kolorystyki elementów.
* Mechanizm walidacji zapobiegający nakładaniu się obiektów graficznych.

### 2.2. Kółko i Krzyżyk (Etap 2)
* Obsługa trybu Gracz vs Gracz oraz Gracz vs Komputer.
* Implementacja logiki PC: blokowanie ruchów przeciwnika i strategiczne rozmieszczanie znaków
* Automatyczna aktualizacja pliku SVG po każdym wykonanym ruchu.
* System kontroli czasu: limit 30 sekund na ruch (wykorzystanie biblioteki ctime).
* Dodałem 2 poziomy trudności w przypadku gry w kółko i krzyżyk: poziom łatwy (1) stawia znaki losowo, a poziom trudny (2) kieruje się następującymi priorytetami: czy może wygrać w tym ruchu, blokowanie gracza, stawianie znaków obok swoich poprzednich, zajmowanie środka planszy, losowy ruch (jest to ulepszona wersja logiki względem tej podanej w instrukcji).

### 2.3. Warcaby (Etap 3)
* Implementacja planszy 8x8 z poprawnym rozstawieniem 24 pionków.
* Obsługa obowiązkowego bicia oraz sekwencji bicia wielokrotnego jednym pionem.
* System zamiany pionka na damkę po dotarciu do krawędzi planszy przeciwnika.
* Logika damki: poruszanie się po przekątnych na dowolną odległość i własna reprezentacja graficzna (korona).
* Funkcja zapisu i odczytu: możliwość wstrzymania stanu gry do pliku tekstowego i wznowienia rozgrywki.

## 3. Instrukcja obsługi
* Kompilacja: Program należy skompilować za pomocą kompilatora standardu C++.
* Uruchomienie: Po starcie aplikacji wyświetlane jest menu główne oferujące wybór trybu gry, generatora kształtów lub pomocy.
* Podgląd graficzny: Należy otworzyć wygenerowany plik .svg w dowolnej przeglądarce internetowej
* Aktualizacja: Po każdym ruchu wykonanym w konsoli należy odświeżyć stronę w przeglądarce (klawisz F5), aby zobaczyć zmiany na planszy.
