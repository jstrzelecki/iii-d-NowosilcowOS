# 🦅 Projekt: Carskie Archiwum Śledcze (Dziady cz. III) 📜

Witajcie w Wilnie, rok 1823! Senator Nowosilcow zarządził masowe aresztowania wileńskiej młodzieży (Filomatów i Filaretów). Waszym zadaniem jest zdigitalizowanie procesu śledczego i stworzenie nowoczesnego "Archiwum Śledczego" w technologii Avalonia UI.

Projekt ten sprawdzi Waszą umiejętność projektowania interfejsów (XAML), obsługi zdarzeń (C#) oraz przesyłania danych (Data Binding).

## 👥 Zasady pracy (Pair Programming)
Pracujecie w parach. Podzielcie się rolami - na przykład: 
* **Programista A (Widok - XAML):** Skupia się na układzie, panelach (Grid, StackPanel), marginesach i estetyce.
* **Programista B (Logika - C#):** Nadaje nazwy kontrolkom (`x:Name`), tworzy zdarzenia (np. `Click`, `ValueChanged`) i dba o to, by aplikacja "żyła".

---
## 🕵️‍♂️ Krok 0: Analiza Wymagań (Requirements Analysis)

Zanim napiszecie pierwszą linijkę kodu XAML, musicie wykonać zadanie, z którym na co dzień mierzą się profesjonalni programiści: **Analizę Wymagań**. 

Klient (w tym przypadku Dyrektor Muzeum) rzadko zna się na technologii. Nie powie Wam: *"Użyjcie Grid z dwiema kolumnami i podepnijcie ComboBox"*. Zamiast tego napisze w potocznym języku, czego oczekuje. Waszym zadaniem jest przetłumaczenie języka biznesowego na techniczny język frameworka Avalonia UI.

### 📝 Wasze zadanie:
1. Przeczytajcie dokładnie wiadomość od klienta na kanale Discord `#business-brief`.
2. Utwórzcie w głównym katalogu Waszego repozytorium plik o nazwie **`Wymagania.md`** (możecie też stworzyć folder `docs` i umieścić go tam).
3. W pliku `Wymagania.md` stwórzcie tabelkę, w której wypiszecie cytaty klienta i przypiszecie im konkretne kontrolki, których użyjecie w kodzie. 

**Przykład, jak ma wyglądać Wasz plik `Wymagania.md`:**

| Potoczne wymaganie klienta | Technologia / Kontrolka Avalonia UI |
| :--- | :--- |
| *"klasyczny pasek menu z opcjami"* | `Menu` oraz `MenuItem` |
| *"zakładki, żeby nie robić bałaganu"* | `TabControl` oraz `TabItem` |
| *"ładny, równy formularz"* | `Grid` |
| ... | ... |

**Ważne:** Dopiero gdy obaj członkowie zespołu (Pary) zgodzą się co do wyboru kontrolek w dokumencie `Wymagania.md`, możecie przejść do pisania kodu!


---

## 🛠️ Wymagania techniczne

Wasza aplikacja musi składać się z jednego głównego okna, które zawiera:
1. Górny pasek **`Menu`** (z opcjami np. *Plik -> Nowy Raport, Wyjdź*).
2. Główny obszar roboczy oparty o **`TabControl`**, podzielony na 3 zakładki (`TabItem`).

Do zbudowania interfejsu musicie użyć następujących kontrolek: `Grid`, `StackPanel`, `WrapPanel`, `ScrollViewer`, `TextBox`, `TextBlock`, `Label`, `Button`, `ComboBox`, `CheckBox`, `Slider`, `ProgressBar`, `NumericUpDown`, `ToolTip`, `DatePicker` oraz `Image`.

---

### 📂 Zakładka 1: "Kartoteka Podejrzanego"
Ta sekcja to formularz osobowy więźnia. Musi być uporządkowana i czytelna.

* **Układ:** Użyjcie **`Grid`**, aby równo ustawić etykiety (lewa kolumna) i pola do wprowadzania danych (prawa kolumna).
* **Portret więźnia:** W prawym górnym rogu umieśćcie kontrolkę **`Image`** (dodajcie dowolną grafikę do folderu `Assets` w projekcie). Obrazek powinien znajdować się wewnątrz kontrolki `Border` z zaokrąglonymi rogami (`CornerRadius`) i przyciętą zawartością (`ClipToBounds="True"`).
* **Dane:**
  * **`Label`** + **`TextBox`**: Imię i Nazwisko (np. *Tomasz Zan*, *Jan Sobolewski*).
  * **`Label`** + **`DatePicker`**: Data aresztowania (pozwala wybrać konkretny dzień z kalendarza).
* **Status:** **`ComboBox`** z wyborem (np. *W śledztwie, Zesłany na Sybir, Oczekuje w celi*).
* **Cechy szczególne:** **`CheckBox`** z napisem *"Przeszedł transformację (np. Gustaw -> Konrad)"*.
* **Akcja:** Duży **`Button`** "Załóż akta". Po jego kliknięciu, na samym dole w **`TextBlock`** ma się pojawić podsumowanie wygenerowane w C# (np. *"Zarejestrowano: Tomasz Zan, Data: 23.10.1823"*).

### ⚡ Zakładka 2: "Przebieg Przesłuchania"
Ta sekcja testuje Waszą umiejętność wiązania danych (Data Binding) i pracy z wartościami liczbowymi.

* **Układ:** Elementy ułożone jeden pod drugim za pomocą **`StackPanel`**.
* **Czas przesłuchania:** Kontrolka **`NumericUpDown`** podpisana jako "Czas trwania przesłuchania (w godzinach)". Ustawcie sensowne `Minimum` i `Maximum`.
* **Poziom buntu (Magia Bindingu!):**
  * Dodajcie **`Slider`** (suwak od 0 do 100) podpisany jako "Skala buntu (Wielka Improwizacja)".
  * Bezpośrednio pod nim dodajcie **`ProgressBar`**.
  * **Zadanie specjalne:** Połączcie Pasek Postępu z Suwakiem za pomocą `{Binding}`, tak aby pasek rósł, gdy przesuwacie suwak – i to wszystko bez użycia kodu C#!
* **Ostrzeżenie:** Dodajcie **`ToolTip`** (podpowiedź po najechaniu myszką) do suwaka z tekstem: *"Uwaga: Poziom powyżej 80 grozi egzorcyzmami Księdza Piotra!"*.

### 🎒 Zakładka 3: "Dowody Rzeczowe"
Ta sekcja testuje dynamiczne układanie elementów, gdy brakuje miejsca na ekranie.

* **Układ główny:** Cała zawartość tej zakładki musi być objęta przez **`ScrollViewer`**, aby w razie dużej liczby dowodów pojawił się pasek przewijania.
* **Siatka na dowody:** Wewnątrz umieśćcie **`WrapPanel`**, który będzie automatycznie przenosił elementy do nowej linii.
* **Logika C#:** * Na górze dodajcie **`TextBox`** ("Nazwa dowodu") oraz **`Button`** ("Rekwiruj").
  * **Zadanie dla zaawansowanych:** Napiszcie zdarzenie w C#, które po kliknięciu przycisku odczytuje tekst z TextBoxa i programowo (z poziomu kodu) tworzy nowy `TextBlock` lub `Border`, a następnie dodaje go jako dziecko do Waszego `WrapPanelu`.

---

## ✅ Kryteria sukcesu (Co będzie oceniane)
1. Czy aplikacja uruchamia się bez błędów?
2. Czy interfejs jest estetyczny (odpowiednie użycie Margin, Padding, wyrównań)?
3. Czy Data Binding pomiędzy Sliderem a ProgressBarem działa poprawnie?
4. Czy kontrolki Image oraz DatePicker wyświetlają się i działają prawidłowo?
5. Czy kod w C# posiada odpowiednio nazwane metody zdarzeniowe?

**Powodzenia! Ku chwale Imperium... to znaczy, powodzenia w kodowaniu!** 💻
