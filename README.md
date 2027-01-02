<img src="docs/naglowek.svg" width="100%" alt="Szkicownik Lab, symulator elektroniki dla Windows">

Budujesz układ na ekranie, piszesz program na Arduino, ESP32 albo Raspberry Pi Pico i od razu widzisz, co się dzieje. Program powstał z myślą o samodzielnej nauce i o sprawdzeniu układu, zanim zaczniesz lutować.

<a href="https://github.com/halSMic/szkicownik-lab/releases/latest"><img src="docs/pobierz.svg" height="44" alt="Pobierz dla Windows"></a>

**Polski** | [English](README.en.md)

![Okno programu: wąż na matrycy LED sterowanej przez Arduino Uno](docs/okno.png)

## Jeden układ, sześć widoków

Pokrętło zmienia jasność diody. Na obrazkach jest cały czas ten sam układ, od przewodów po gotową płytkę.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/w-uklad.png" width="100%" alt="Arduino Uno, płytka stykowa, dioda i potencjometr"><br><b>Układ</b><br>Płytki stykowe, elementy, układy scalone, czujniki, silniki i wyświetlacze. Przewody program może ułożyć sam.</td>
    <td width="50%" valign="top"><img src="docs/w-program.png" width="100%" alt="Edytor programu i monitor portu szeregowego"><br><b>Program</b><br>Arduino Uno, Nano i Mega, ESP32, ESP8266, Raspberry Pi Pico i micro:bit, w Arduino C++ albo MicroPythonie. Możesz przejść program krok po kroku.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/w-pomiar.png" width="100%" alt="Oscyloskop pokazuje impulsy PWM"><br><b>Pomiary</b><br>Mierniki, oscyloskop, wykresy w czasie, charakterystyki i częstotliwość.</td>
    <td width="50%" valign="top"><img src="docs/w-schemat.png" width="100%" alt="Schemat z napięciami i prądami"><br><b>Schemat</b><br>Powstaje z układu i pokazuje napięcia oraz prądy.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/w-plytka.png" width="100%" alt="Projekt płytki drukowanej"><br><b>Płytka drukowana</b><br>Też powstaje z układu. Zapiszesz ją do Gerbera albo KiCada.</td>
    <td width="50%" valign="top"><img src="docs/w-montaz.png" width="100%" alt="Instrukcja montażu, krok 8 z 12"><br><b>Montaż</b><br>Instrukcja krok po kroku: co wziąć i w który otwór włożyć.</td>
  </tr>
</table>

## Nauka i szukanie błędów

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/w-cwiczenia.png" width="100%" alt="Lista ćwiczeń"><br><b>67 ćwiczeń</b><br>Od zapalenia żarówki do projektu płytki. Program sam sprawdza rozwiązanie.</td>
    <td width="50%" valign="top"><img src="docs/w-przyklady.png" width="100%" alt="Lista przykładów"><br><b>74 gotowe przykłady</b><br>W tym całe urządzenia i gry. Każdy możesz zmienić.</td>
  </tr>
</table>

- **Własne płytki** narysujesz od zera albo odczytasz ze zdjęcia. Elementy SMD wstawiasz jednym kliknięciem w pole.
- **Komunikacja:** podgląd I2C, SPI i portu szeregowego z podpowiedzią, dlaczego moduł milczy.
- **Dlaczego nie działa?** Ten przycisk szuka przyczyny w połączeniach i w programie.
- **Samouczek** pokazuje program przy pierwszym uruchomieniu. Możesz też układać własne zadania i zestawy.
- **Dokumenty:** lista elementów i sprawozdanie do Worda.
- **Dla dociekliwych:** własne wzory na wykresach, modele SPICE, temperatura i rozrzut elementów. Plik `.hex` dla Arduino wykonuje emulator prawdziwego procesora AVR.

## Pobieranie

1. Ze strony [ostatniego wydania](../../releases/latest) pobierz `Szkicownik_Lab.zip`.
2. Rozpakuj archiwum i uruchom **Instalator Szkicownik Lab.exe**. Nie potrzebujesz uprawnień administratora.
3. Windows może pokazać okno „System Windows ochronił ten komputer”, bo program nie ma płatnego podpisu cyfrowego. Kliknij **Więcej informacji**, a potem **Uruchom mimo to**. Rób tak tylko z plikiem pobranym z tego repozytorium.

Przy pierwszym uruchomieniu program jest w języku systemu: polskim albo angielskim. Zmienisz go w Ustawieniach, w dziale **Język**.

Potrzebny jest Windows 10 lub 11 w wersji 64-bitowej. Nową wersję instalujesz na starą, a projekty i własne pliki zostają.

## O czym warto wiedzieć

> **Wyniki są przybliżone.** Program służy do nauki i nie zastępuje pomiaru ani noty katalogowej. Nie projektuj w nim układów na 230 V.

- ESP32, ESP8266 i Pico działają w uproszczonym środowisku, więc nie każda biblioteka się uruchomi.
- Wi-Fi, MQTT i Bluetooth są udawane. Nic nie wychodzi poza komputer.
- Raz dziennie program sprawdza na GitHubie, czy jest nowa wersja. Gdy jest, zainstaluje ją po jednym kliknięciu. Sprawdzanie możesz wyłączyć w Ustawieniach. Bez internetu działa tak samo.
- Własną płytkę program odczyta ze zdjęcia, ale na gęstych płytkach wynik trzeba poprawić.
- micro:bit działa tylko z MicroPythonem. Nie ma programów z bloczków.
- Twoje pliki leżą obok programu w folderach `Libraries`, `Exercises`, `Examples` i `Parts`, w podfolderach `My own`.

## Zgłaszanie błędów

W programie kliknij ikonę dymku w prawym górnym rogu. Program zapisze jeden plik zip z opisem, projektem i danymi technicznymi. Dołącz go do nowego [zgłoszenia](../../issues). Zgłoszenia są publiczne, więc nie wpisuj w nich danych, których nie chcesz pokazywać.

## Licencja

| Kto | Na jakich zasadach |
| --- | --- |
| Osoby prywatne | **Za darmo**, na własny, niekomercyjny użytek: do nauki, hobby i domowych projektów |
| Szkoły, uczelnie, firmy i inne organizacje | Po wcześniejszym uzgodnieniu z autorem |
| Prowadzenie zajęć, praca zawodowa, zarabianie na programie | Po wcześniejszym uzgodnieniu z autorem |

O zgodę możesz poprosić w [zgłoszeniu](../../issues).

Niezmienione kopie możesz przekazywać za darmo innym osobom prywatnym. Kod źródłowy nie jest publiczny. Kolejne wersje mogą mieć inne warunki. To nie jest licencja open source. Obowiązuje pełny tekst z pliku [LICENSE](LICENSE).

Składniki innych autorów mają własne licencje, w pliku [LICENCJE.txt](LICENCJE.txt): emulator AVR [avr8js](https://github.com/wokwi/avr8js) (MIT), czcionka Barlow Semi Condensed (SIL OFL 1.1), czcionka, obrazki i melodie micro:bita od BBC, Lancaster University i autorów MicroPythona (MIT), WebView2 Loader firmy Microsoft (BSD) i biblioteka uruchomieniowa mingw-w64 (ZPL 2.1).

Nazwy Arduino, Raspberry Pi, ESP32 i inne należą do ich właścicieli. Program nie jest z nimi związany.

## Autor

Michał Świerczyński. Program, razem z kodem, powstał z pomocą AI (Claude).
