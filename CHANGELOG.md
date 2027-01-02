# Lista zmian

Ten plik powstaje z `src/zmiany.js` podczas budowania.

## 6.2 (2 stycznia 2027)

### Nowe

- Własne płytki wróciły. Wczytaj zdjęcie, a program sam znajdzie krawędzie, otwory, pola SMD i ścieżki. Czyta też czarno-białe rysunki ścieżek i płytki uniwersalne.
- Elementy SMD na własnej płytce: kliknij puste pola i wybierz rezystor, kondensator, diodę, LED RGB, tranzystor albo układ scalony. Od razu działają w symulacji.
- Program krok po kroku: zatrzymujesz go w wybranej linii, przechodzisz po jednej instrukcji i widzisz wartości zmiennych oraz stan pinów. Działa w C++ i w MicroPythonie.
- Karta „Komunikacja” pokazuje, co płytka wysyła i odbiera przez I2C, SPI i port szeregowy, i podpowiada, dlaczego moduł nie odpowiada.
- Aktualizacja jednym kliknięciem: następną wersję program sam pobierze, sprawdzi i zainstaluje, a potem otworzy się z tym samym projektem.
- Nowa płytka micro:bit V2 z wyświetlaczem, przyciskami, czujnikami, głośnikiem i radiem.
- Nowe moduły: GPS, Bluetooth HC-05, odtwarzacz MP3, czujnik gestów, pola dotykowe, ekran Nokia 5110, ekspander na 16 pinów, czujniki nacisku, ugięcia, obrotów i wstrząsów, serwo ciągłe, klawiatury 3×4 i 1×4, tyrystor i triak.
- Prawie 30 nowych tranzystorów, diod, stabilizatorów i układów logicznych, między innymi CD4013, CD4026 i CD4060.
- 14 nowych przykładów i 7 nowych ćwiczeń: prędkościomierz GPS, dotykowe pianino, samochodzik sterowany z telefonu, chwytak, który czuje nacisk, włącznik na jeden przycisk i inne.
- Szybkie dodawanie: kliknij dwa razy puste miejsce na stole albo naciśnij E i wpisz nazwę elementu. Działają też nazwy potoczne, na przykład opornik i głośnik.

### Zmienione

- Edytor płytek jest dużo prostszy: cztery narzędzia na wierzchu, a rzadziej używane pod przyciskiem „Więcej”.
- Ćwiczenia mają wyszukiwarkę, a zadania z Wi-Fi, radiem i Pythonem osobny rozdział. Układy logiczne na liście elementów są podzielone na bramki i resztę.
- Foldery obok programu mają angielskie nazwy: Libraries, Exercises, Examples i Parts, a w nich Built-in i My own. Twoje pliki przeniosą się same przy pierwszym uruchomieniu.
- Moduły na I2C i SPI potrzebują tyle czasu, co prawdziwe, więc program, który ciągle odświeża ekran, działa wolniej niż w poprzednich wersjach.

### Poprawione

- Przykład „Pulsometr z ekranem OLED” uśrednia trzy uderzenia, dzięki czemu wynik nie skacze.
- Polskie litery wysyłane z jednej płytki do drugiej albo do modułu Bluetooth dochodzą bez zmian.

## 6.1 (1 stycznia 2027)

### Nowe

- 20 nowych przykładów, razem jest ich 60. Całe urządzenia: pianino z nagrywaniem, budzik z drzemką, sejf z pokrętłem, inteligentny dom na stronie WWW, lampka na Bluetooth, licznik rowerowy. Gry: spadające klocki, pong dla dwóch osób, skoki przez kaktusy. Układy bez procesora: zasilacz z mostkiem, lampka zmierzchowa, wskaźnik akumulatora i teleturniej.
- 14 nowych ćwiczeń, razem jest ich 60. Od ładowania kondensatora i łączenia rezystorów, przez kostkę do gry, miernik refleksu i wagę kuchenną, po robota jadącego po linii, pamięć z bramek i MicroPythona.
- Gry mają w Przykładach osobny dział.
- Przycisk ma nowy wygląd. Kolor guzika wybierzesz w panelu po prawej albo pod prawym przyciskiem myszy.

### Poprawione

- Przykład „Cztery czujniki na jednym wejściu” pokazywał czujniki w złej kolejności.
- Przykład „Pulsometr z ekranem OLED” gubił uderzenia przy szybkim pulsie.
- W przykładach „Serwo sterowane pokrętłem” i „Cztery czujniki…” pokrętła działają w dobrą stronę: w prawo znaczy więcej.
- Kilka podpowiedzi „Wypróbuj” obiecywało coś, czego nie dało się zobaczyć. Wszystkie są teraz sprawdzone.
- Programy na płytkach: polskie litery przychodzą poprawnie przez port szeregowy i Bluetooth, micros() w przerwaniu podaje chwilę zdarzenia, a random() działa też bez argumentów.
- „Dlaczego nie działa?” rozumie kilka stałych zapisanych w jednym wierszu programu, a przewody na schemacie nie rozgałęziają się już na skrzyżowaniach.
- Wersja angielska: poprawione napisy na wyświetlaczu w strzelnicy i program w ćwiczeniu „Zamek szyfrowy”.

## 6.0 (1 stycznia 2027)

### Nowe

- Program jest też po angielsku: menu, elementy, ćwiczenia, przykłady, pomoc i komunikaty. Język zmienisz w Ustawieniach, w dziale „Język”.
- Instalator, licencja i instrukcje w folderach są po polsku i po angielsku.

### Poprawione

- Mikser kolorów na trzech suwakach nie przeciąża już USB, gdy ustawisz jasne kolory.

## 5.5 (1 stycznia 2027)

### Zmienione

- Tworzenie i edycja własnych płytek są na razie wyłączone, bo wymagają dopracowania. Płytki, które już masz na liście i w projektach, dalej działają.
- Program ma licencję: ta wersja jest bezpłatna dla osób prywatnych, na własny, niekomercyjny użytek. Szkoły, uczelnie i firmy muszą uzgodnić używanie z autorem. Jej treść jest w Pomocy, w temacie „O programie i licencje”.

### Poprawione

- Układ, w którym przekaźnik albo przetwornica bez przerwy się przełącza, nie zatrzymuje już symulacji. Program pokazuje, co sprawdzić.
- Esc przerywa rysowanie przewodu także zaraz po wybraniu „Zacznij stąd przewód” z menu.

## 5.4 (30 grudnia 2026)

### Nowe

- Prawy przycisk myszy na własnej płytce, na liście i na stole, otwiera jej edycję. Na liście możesz też zrobić kopię i usunąć płytkę.
- Ze zdjęcia odczytywane są też pola SMD, przelotki i pola bez widocznych dziur.

### Poprawione

- Dużo dokładniejsze odczytywanie ścieżek: także cienkich, ciemniejszych od laminatu, gęsto ułożonych i krótkich mostków między kołkami.
- Otwory montażowe wykrywane są też wtedy, gdy widać w nich ściankę albo cień.
- Zdjęcie przycięte równo do krawędzi płytki nie psuje już odczytu.

## 5.3 (30 grudnia 2026)

### Nowe

- Ze zdjęcia powstaje czysty rysunek płytki: laminat w jej kolorze, pola i ścieżki. Przełącznik „Tło” w edytorze przywraca zdjęcie.
- Program odczytuje ze zdjęcia widoczne ścieżki i robi z nich prawdziwe połączenia.
- Ścieżki możesz rysować i poprawiać ręcznie: z załamaniami, odgałęzieniami i dowolną szerokością. Narzędzie „Ścieżka”, klawisz C.
- Podczas symulacji widać prąd płynący w ścieżkach własnej płytki.

## 5.2 (30 grudnia 2026)

### Nowe

- Własna płytka ze zdjęcia robi się teraz sama. Program znajduje krawędzie, odczytuje kształt z wycięciami, wstawia kołki i otwory montażowe.
- Wymiary płytki liczą się z rozstawu kołków 2,54 mm. Gdy poprawisz jeden wymiar, przelicza się cała płytka.
- Kształt płytki można poprawiać, przeciągając jego punkty narzędziem „Kształt płytki”.

### Poprawione

- Wcześniej trzeba było ręcznie ustawić rogi i obwodzić każde złącze osobno.

## 5.1 (30 grudnia 2026)

### Nowe

- Własne płytki: narysuj je od zera albo na podstawie zdjęcia. Przycisk „+ Własna płytka” jest na końcu listy elementów.
- Na własnej płytce możesz mieć kołki, pola stykowe z szynami, połączenia, napisy, otwory i przylutowane elementy. Płytka działa w symulacji.
- Program sam prostuje zdjęcie zrobione pod kątem i szuka na nim kołków złączy.
- Ta lista zmian. Zawsze znajdziesz ją w Pomocy, w temacie „Co nowego”.

### Zmienione

- Nowy rysunek cewki: rdzeń i zwoje, a pod spodem nazwa i wartość.
- Arduino Uno i Mega mają prawdziwy obrys, a otwory leżą tam, gdzie na prawdziwych płytkach.
- Moduły wpięte w płytkę stykową przesuwają się razem z nią.

### Poprawione

- Miarka pokazuje otwory montażowe dokładnie tam, gdzie są na rysunku, także po obróceniu elementu.

## 5.0 (30 grudnia 2026)

### Nowe

- Menu pod prawym przyciskiem myszy na elementach, przewodach, otworach i pustym stole.
- Gotowe urządzenia w Przykładach, między innymi gry, stacja pogodowa, szklarnia, ramię robota i alarm.
- 17 nowych elementów: ekran TFT, matryca NeoPixel, karta SD, radio nRF24L01, BME280, TB6612, syrena i inne.
- 7 nowych ćwiczeń.

### Zmienione

- Wygląd, stół i wykresy są w jednym dziale ustawień. Doszły nowe opcje.
- Lista elementów ma znaki działów i trzy wielkości obrazków.

## 4.9 (30 grudnia 2026)

### Zmienione

- Ustawienia są podzielone na działy i mają wyszukiwarkę.

## 4.8 (30 grudnia 2026)

### Zmienione

- Okienko elementu nie zasłania już układu.
- Komunikaty o błędach w programie dokładniej wskazują miejsce, na przykład brak średnika.

## 4.7 (30 grudnia 2026)

### Nowe

- Przycisk „Uporządkuj przewody”.
- Przycisk reset i diody L, TX, RX na płytkach z procesorem.
- Powiększanie obrazków w przykładach i ćwiczeniach.
