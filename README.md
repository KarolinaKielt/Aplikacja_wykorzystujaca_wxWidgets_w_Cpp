# 🧩 Układanka — gra puzzle w C++ z wxWidgets

Desktopowa aplikacja w C++ zbudowana w środowisku **CodeBlocks** z wykorzystaniem biblioteki **wxWidgets**. Jest to klasyczna gra typu sliding puzzle (układanka 4×4), w której celem jest ułożenie pomieszanego obrazka poprzez przesuwanie kafelków na wolne miejsce.

---

## 👥 Autorki

**Karolina Kiełt**, **Magdalena Kondraszewicz**, **Monika Korniak** – [@KarolinaKielt](https://github.com/KarolinaKielt)

---

## 📋 Zawartość repozytorium

| Plik / Folder | Opis |
|---|---|
| `Ukladanka/` | Kod źródłowy projektu C++ (pliki `.cpp`, `.h`, projekt CodeBlocks) |
| `Projekt.pdf` | Dokumentacja projektu z opisem technicznym i zrzutami ekranu |

---

## 🎮 Opis gry

Gra startuje z pomieszanymi kafelkami i jednym **czarnym polem** w prawym dolnym rogu planszy 4×4. Gracz klika na kafelki sąsiadujące z czarnym polem — kliknięty kafelek zamienia się z nim miejscami. Celem jest ułożenie wszystkich 15 kafelków tak, aby odtworzyć oryginalny obrazek. Po ułożeniu układanki pojawia się komunikat **„Bravo!"**.

---

## ✨ Funkcjonalności

| Przycisk | Działanie |
|---|---|
| **Pomieszaj** | Losuje nowe ułożenie kafelków i resetuje licznik czasu |
| **Ułóż obrazek** | Automatycznie układa obrazek (reset do stanu docelowego) |
| **Losuj obrazek** | Losuje nowy obrazek spośród dostępnych fotografii |
| **Obrazek dla dzieci** | Przełącza na wersję z obrazkiem przeznaczonym dla dzieci |
| **Licznik czasu** | Wyświetla czas układania w sekundach, resetowany przy każdym „Pomieszaj" |

Gra oferuje kilka **wbudowanych obrazków** do wyboru — zarówno fotografie dla dorosłych (np. pejzaże miejskie, górskie krajobrazy), jak i kolorowe ilustracje dla dzieci.

---

## 🏗️ Architektura kodu

### Klasa `ukladanka`

Główna klasa logiki gry z następującymi metodami:

| Metoda | Opis |
|---|---|
| `ukladanka()` | Konstruktor — wywołuje metodę `losowanie()` przy starcie |
| `losowanie()` | Losuje nowe ułożenie kafelków |
| `czyBylaWylosowana()` | Metoda pomocnicza losowania — zapewnia, że każdy kafelek ma przypisane unikalne miejsce |
| `czyMoznaRuszyc()` | Sprawdza, czy dany kafelek sąsiaduje bezpośrednio z czarnym polem |
| `czyRozwiazane()` | Sprawdza, czy aktualne ułożenie kafelków odpowiada ułożeniu docelowemu |
| `reset()` | Przywraca kafelki do ułożonego stanu (układa obrazek) |

### Kluczowe elementy implementacji

- **`wxBitmapButton`** — przyciski z grafiką przypisane do każdego pola planszy, umożliwiające wyświetlanie i podmianę kafelków
- **Plansza** jako tablica 16 elementów (`plansza[16]`) z mapowaniem pozycji na obrazki (`obrazki[17]`)
- Wybór obrazka realizowany losowo przez `rand() % 3` spośród zestawu dostępnych grafik

---

## 🖼️ Zrzuty ekranu

| Stan gry | Opis |
|---|---|
| **Start** | Pomieszane kafelki, czarne pole w rogu, licznik aktywny |
| **W trakcie gry** | Kafelki przesuwane kliknięciem obok czarnego pola |
| **Wygrana** | Ułożony obrazek + komunikat „Bravo!" |
| **Obrazek dla dzieci** | Kolorowa ilustracja zwierzęca zamiast fotografii |

---

## 🚀 Uruchomienie

### Wymagania

- [CodeBlocks](https://www.codeblocks.org/) z kompilatorem MinGW
- Biblioteka [wxWidgets](https://www.wxwidgets.org/) (≥ 3.0) skonfigurowana w CodeBlocks

### Kompilacja

1. Otwórz plik projektu `.cbp` z folderu `Ukladanka/` w CodeBlocks.
2. Upewnij się, że ścieżki do nagłówków i bibliotek wxWidgets są poprawnie skonfigurowane w ustawieniach projektu.
3. Skompiluj i uruchom (`F9`).

> **Uwaga:** Obrazki (`grafiki/*.jpg`) muszą znajdować się w tym samym katalogu co plik wykonywalny lub w ścieżce wskazanej w kodzie.

---

## 🛠️ Technologie

![C++](https://img.shields.io/badge/C++-%2300599C.svg?style=flat&logo=c%2B%2B&logoColor=white)
![wxWidgets](https://img.shields.io/badge/wxWidgets-blue?style=flat)
![CodeBlocks](https://img.shields.io/badge/CodeBlocks-navy?style=flat)

- **[wxWidgets](https://www.wxwidgets.org/)** — wieloplatformowa biblioteka GUI dla C++
- **[CodeBlocks](https://www.codeblocks.org/)** — środowisko programistyczne
- **wxBitmapButton** — przyciski graficzne jako kafelki planszy
- **C++** — logika gry, obsługa zdarzeń, zarządzanie stanem planszy
