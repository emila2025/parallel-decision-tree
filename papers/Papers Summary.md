# Literatura – równoległe drzewa decyzyjne

## Zestawienie artykułów

| # | Praca | Rok / źródło | Krótki komentarz |
|---|-------|--------------|------------------|
| 1 | Shafer, Agrawal, Mehta *SPRINT: A Scalable Parallel Classifier for Data Mining* | 1996, VLDB | Klasyk. Listy atrybutów posortowane raz na początku, wskaźnik Gini'ego, tablica haszująca do podziału list. Podstawa pod algorytm z kolumnową reprezentacją danych. |
| 2 | Srivastava, Han, Kumar, Singh *Parallel Formulations of Decision-Tree Classification Algorithms* | 1999, Data Mining and Knowledge Discovery | Główny szkielet teoretyczny: podejście synchroniczne, partycjonowane i hybrydowe, z analizą kosztów obliczeń i komunikacji. |
| 3 | Panda, Herbach, Basu, Bayardo *PLANET: Massively Parallel Learning of Tree Ensembles with MapReduce* | 2009, PVLDB | Budowa drzewa poziom po poziomie, kolejka węzłów, histogramy jako agregaty statystyk (map-reduce), przełączanie na pracę w pamięci dla małych węzłów. |
| 4 | Chen, Guestrin *XGBoost: A Scalable Tree Boosting System* | 2016, KDD | Nowoczesne szukanie podziałów: metoda dokładna i przybliżona (kwantyle), obsługa braków danych, bloki kolumnowe, struktury przyjazne pamięci podręcznej. |
| 5 | Ghimire, Amsaad *A Parallel Approach to Enhance the Performance of Supervised ML Realized in a Multicore Environment* | 2024, Machine Learning and Knowledge Extraction (MDPI) | Najbliższe warunkom projektu (Python, CPU wielordzeniowy). Równoległość na poziomie drzew w lesie, przyspieszenie 1,7x (małe dane) i 3,8x (duże, 4 rdzenie), bez straty dokładności. |
| 6 | Loreti, Visani *Parallel approaches for a decision tree-based explainability algorithm* | 2024, Future Generation Computer Systems (ScienceDirect) | Porównanie czterech strategii równoległych w Pythonie (Ray): po cechach, po węzłach, asynchroniczna i mieszana, plus przegląd literatury i wyniki przyspieszeń. |

## Przegląd artykułów

## 1. SPRINT (Shafer, Agrawal, Mehta, 1996)
- **Problem:** klasyfikator drzewem decyzyjnym, który nie wymaga trzymania całych danych w pamięci.
- **Listy atrybutów:** każda cecha ma własną listę (wartość, klasa, id rekordu). Cechy ciągłe sortuje się **raz**, na początku.
- **Podział węzła:** skan każdej listy z dwoma histogramami klas (C_below i C_above). Indeks Gini'ego liczony dla każdego możliwego progu.
- **Dzielenie list:** lista cechy wygrywającej dzieli się według progu. Pozostałe listy dzielone są przez tablicę haszującą (id rekordu → dziecko), z zachowaniem posortowania.
- **Równoległość:** każda lista atrybutów jest dzielona po równo między procesory. Każdy skanuje swój fragment, a lokalne histogramy łączone są w globalne. Wybór najlepszego podziału odbywa się wspólnie.
- **Wada:** tablica haszująca musi być pełna na każdym procesorze, więc zużycie pamięci i komunikacja rosną liniowo z liczbą rekordów.

## 2. Srivastava, Han, Kumar, Singh (1999)
- **Podejście synchroniczne:** wszystkie procesory razem przetwarzają ten sam poziom drzewa. Dane są rozdzielone między nich, a statystyki podziałów zbierane i sumowane globalnie. Brak przenoszenia danych, ale koszt komunikacji rośnie wraz z szerokością poziomu.
- **Podejście partycjonowane:** grupa procesorów rozdziela się między dzieci węzła, a dane są przetasowywane. Gdy procesor odpowiada za całe poddrzewo, pracuje bez komunikacji. Wady: kosztowne przenoszenie danych u góry drzewa i nierówne obciążenie, bo liczba rekordów w węźle nie oddaje pracy potrzebnej na poddrzewo.
- **Podejście hybrydowe:** zaczyna synchronicznie i dopóki koszt komunikacji jest niski, tak zostaje. Gdy przekroczy kryterium, dzieli procesory i front drzewa na dwie grupy o zbliżonej liczbie rekordów i dalej każda grupa działa asynchronicznie. Bezczynne grupy dołączają do innych.
- **Kryterium przełączenia:** porównanie kosztu komunikacji do kosztu przenoszenia danych (analiza kosztów w pracy).
- **Wynik:** bardzo dobre przyspieszenia i skalowalność na IBM SP-2.

## 3. PLANET (Panda i in., 2009)
- **Budowa poziom po poziomie** przez kolejkę zadań: kontroler utrzymuje kolejkę węzłów do rozwinięcia i kolejkę węzłów małych.
- **Duże węzły (ExpandNodes):** mappery liczą dla każdego węzła i cechy statystyki (przybliżone histogramy ekwiwolumenowe dla cech ciągłych). Reducery sumują je i wybierają najlepszy podział. Jedno zadanie obsługuje wiele węzłów naraz.
- **Małe węzły (InMemory):** gdy dane węzła mieszczą się w pamięci, całe poddrzewo budowane jest lokalnie jednym zadaniem.
- **Zespoły:** to samo zadanie obsługuje węzły z różnych drzew, co poprawia wykorzystanie zasobów.
- **Optymalizacje:** grupowanie węzłów w jedno zadanie, przełączanie na tryb pamięciowy, rozmiar zadań dopasowany do narzutu uruchamiania.

## 4. XGBoost (Chen, Guestrin, 2016)
- **Szukanie podziałów:** algorytm dokładny (skan posortowanych wartości) oraz przybliżony (kandydaci z kwantyli, histogramy gradientów w kubełkach).
- **Ważony szkic kwantyli:** wybór kandydatów z gwarancjami dokładności, z wagami będącymi drugimi pochodnymi.
- **Algorytm świadomy rzadkości:** każdy węzeł ma domyślny kierunek dla braków danych, wybierany przez próbę obu kierunków, a przetwarzane są tylko niezerowe wpisy.
- **Struktura bloków:** dane trzymane w blokach kolumnowych, posortowane raz i skompresowane. Pozwala to na równoległe szukanie podziałów po cechach (każdy wątek inny zbiór kolumn).
- **Optymalizacja pamięci podręcznej:** bufory na statystyki gradientów, aby uniknąć losowych dostępów do pamięci.
- **Poza pamięcią:** bloki na dysku, kompresja i dzielenie między dyskami.

## 5. Ghimire, Amsaad (2024)
- **Cel:** przyspieszenie klasyfikatorów zespołowych (Random Forest, XGBoost, AdaBoost) i KNN na CPU wielordzeniowym.
- **Podział danych:** losowe próbki bootstrap, po jednej na drzewo.
- **Podział pracy:** drzewa dzielone w grupy tak, aby wykorzystać wszystkie dostępne rdzenie. Każdy rdzeń trenuje swoje drzewa niezależnie.
- **Wynik:** na 4 rdzeniach 1,7x przyspieszenia dla małych i 3,8x dla dużych zbiorów, bez zmiany dokładności.
- **Metodyka:** trzy konfiguracje sprzętowe, dwa zbiory (jakość wina i oszustwa kartowe), wykresy czasu od liczby rdzeni.

## 6. Loreti, Visani (2024)
- **Kontekst:** równoległe budowanie drzewa algorytmu GLEAMS (surogat wyjaśniający), w Pythonie z biblioteką Ray.
- **VD‑GLEAMS (po cechach):** w każdym węźle najlepszy podział dla każdej cechy liczony przez osobnego pracownika, a drzewo składa proces główny.
- **T‑GLEAMS (po zadaniach):** każdy węzeł to osobne zadanie rekurencyjne. Unika się `ray.get()`, bo blokuje pracowników. Zadanie zwraca referencje do dzieci, a drzewo składane jest później asynchronicznie.
- **Wariant asynchroniczny (asyncio):** współprogramy zamiast blokujących oczekiwań.
- **VDT‑GLEAMS (mieszane):** równoległość po węzłach i po cechach naraz. W teorii najlepsza, ale w praktyce problematyczna, bo pracownicy czekają na wyniki dzieci.
- **Wnioski z pomiarów:** większość rozwiązań ma lepsze przyspieszenia wraz z liczbą wymiarów. Wariant czysto po cechach daje ograniczone przyspieszenie. Wariant asynchroniczny bywa najlepszy. Zrównoleglenie zmniejsza też zużycie energii.


## Podejścia, które warto wykorzystać w projekcie

### 1. Równoległość po cechach (dane pionowo) – szukanie najlepszego podziału
*Źródła:*
- *Loreti, D., Visani, G. – Parallel approaches for a decision tree-based explainability algorithm (2024), Future Generation Computer Systems 158, 308–322 (warianty VD‑GLEAMS)*
- *Shafer, J., Agrawal, R., Mehta, M. – SPRINT: A Scalable Parallel Classifier for Data Mining (1996), VLDB*
- *Chen, T., Guestrin, C. – XGBoost: A Scalable Tree Boosting System (2016), KDD*

W każdym węźle drzewa ocena podziałów dla poszczególnych cech jest od siebie niezależna. Każdy proces liczy najlepszy próg dla swojego podzbioru cech (sortowanie wartości, skan z histogramem klas, indeks Gini'ego), a następnie wybierany jest podział z najlepszym wynikiem. Najprostsza do wdrożenia w Pythonie (`multiprocessing`, `concurrent.futures`), ale daje ograniczone przyspieszenie przy małej liczbie cech i narzut przy małych węzłach.

### 2. Równoległość po węzłach (zadania) – niezależne poddrzewa
*Źródła:*
- *Srivastava, A., Han, E.-H., Kumar, V., Singh, V. – Parallel Formulations of Decision-Tree Classification Algorithms (1999), Data Mining and Knowledge Discovery 3, 237–261 (podejście partycjonowane)*
- *Loreti, D., Visani, G. – Parallel approaches for a decision tree-based explainability algorithm (2024), Future Generation Computer Systems 158, 308–322 (wariant T‑GLEAMS)*

Po podziale węzła lewe i prawe poddrzewo budowane są niezależnie, jako osobne zadania. Brak komunikacji po rozdzieleniu pracy. Wady: u góry drzewa jest mało zadań (korzeń to jedno zadanie), a obciążenie bywa nierówne (liczba rekordów nie oddaje pracy potrzebnej na poddrzewo).

### 3. Podejście hybrydowe (synchroniczne → partycjonowane)
*Źródło: Srivastava, A., Han, E.-H., Kumar, V., Singh, V. – Parallel Formulations of Decision-Tree Classification Algorithms (1999), Data Mining and Knowledge Discovery 3, 237–261*

Na górze drzewa wszyscy pracownicy wspólnie przetwarzają węzły danego poziomu (podejście synchroniczne, równoległość po danych lub cechach). Gdy front drzewa jest wystarczająco szeroki, a koszt komunikacji rośnie, przechodzi się na niezależną pracę nad poddrzewami. To jest rozsądny wzorzec dla własnego algorytmu: równoległość po cechach u korzenia, a po węzłach głębiej. Ta praca dostarcza też kryterium przełączenia i analizę kosztów, przydatne do sprawozdania.

### 4. Budowa poziom po poziomie z histogramami i kolejką węzłów
*Źródła:*
- *Panda, B., Herbach, J. S., Basu, S., Bayardo, R. J. – PLANET: Massively Parallel Learning of Tree Ensembles with MapReduce (2009), Proceedings of the VLDB Endowment*
- *Chen, T., Guestrin, C. – XGBoost: A Scalable Tree Boosting System (2016), KDD (algorytm przybliżony)*

Zamiast sortować wartości w każdym węźle, cechy ciągłe dyskretyzuje się do kubełków (histogramów lub kwantyli). Każdy proces liczy histogramy klas na swojej części danych dla wszystkich węzłów danego poziomu, po czym histogramy są sumowane i wybierany jest najlepszy podział. Dzięki temu równoległość po danych jest tania (przesyłane są małe agregaty, nie rekordy). PLANET dodatkowo przełącza się na zwykłą budowę w pamięci, gdy węzeł ma mało rekordów, co warto powtórzyć.

### 5. Wstępnie posortowane listy atrybutów
*Źródło: Shafer, J., Agrawal, R., Mehta, M. – SPRINT: A Scalable Parallel Classifier for Data Mining (1996), Proceedings of the 22nd VLDB Conference, Mumbai*

Każdą cechę sortuje się raz na początku, a przy podziale listy dzieli się z zachowaniem porządku (przez tablicę haszującą rekord → dziecko), więc kolejne sortowania nie są potrzebne. W Pythonie można to zastąpić tablicami NumPy z posortowanymi indeksami. Dobre uzupełnienie podejścia 1 do wariantu dokładnego (bez dyskretyzacji).

### 6. Równoległość na poziomie drzew (zespoły) – punkt odniesienia
*Źródło: Ghimire, A., Amsaad, F. – A Parallel Approach to Enhance the Performance of Supervised Machine Learning Realized in a Multicore Environment (2024), Machine Learning and Knowledge Extraction 6(3), 1840–1856*

Niezależne drzewa lasu losowego trenowane są równolegle na próbkach bootstrap. To trywialnie skalowalne, ale dotyczy zespołów, nie pojedynczego drzewa, więc w projekcie najlepiej użyć tego jako porównania (baseline) i jako inspiracji do metodyki pomiarów: liczba rdzeni, czas treningu, dokładność bez zmian, kilka zbiorów danych o różnej wielkości.

### 7. Szczegóły wykonania i dobre praktyki
- **Asynchroniczne zadania zamiast blokujących** (*Loreti, D., Visani, G. – Parallel approaches for a decision tree-based explainability algorithm, 2024*): węzeł nie czeka na wynik dzieci, tylko zwraca referencje, a drzewo składa się na końcu. Unika to blokowania i mnożenia procesów roboczych przy głębokich drzewach.
- **Obsługa braków danych i rzadkich cech** (*Chen, T., Guestrin, C. – XGBoost: A Scalable Tree Boosting System, 2016*): domyślny kierunek dla brakujących wartości wybierany podczas szukania podziału.
- **Mierzenie** (*Ghimire, A., Amsaad, F., 2024; Srivastava i in., 1999*): przyspieszenie i efektywność względem wersji sekwencyjnej, zależność od liczby rdzeni i rozmiaru danych, potwierdzenie, że wynikowe drzewo jest takie samo jak sekwencyjne.

## Strategie podziału pracy i danych między procesy

1. podział po cechach (każdy proces ma inne kolumny)
2. podział po węzłach (każdy proces ma inne poddrzewo)
3. hybryda (synchroniczne → partycjonowane), czyli kiedy przechodzić z jednego podziału na drugi
4. podział po drzewach lasu (tylko jako punkt odniesienia - jest to zadanie trywialne; mozemy u siebie wykorzystać wzór metodyki pomiarów)


## Techniki algorytmiczne i implementacyjne, które przyspieszają obliczenia w danym procesie lub zmniejszają komunikację:

1. Histogramy i kubełki: zmienia sposób liczenia podziału. Daje jednak też wariant równoległości po danych: każdy proces liczy histogramy na swoich wierszach i się je sumuje.
2. Posortowane listy atrybutów: unika wielokrotnego sortowania i dobrze łączy się z podziałem po cechach.
3. Asynchroniczność, pamięć współdzielona, braki danych, pomiary: szczegóły wykonania.