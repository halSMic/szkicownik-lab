<p align="center"><img src="docs/ikona.svg" width="96" alt=""></p>
<h1 align="center">Szkicownik Lab</h1>
<p align="center">Symulator elektroniki dla Windows, po polsku i angielsku. Działa bez internetu.</p>
<p align="center"><b>Polski</b> · <a href="README.en.md">English</a></p>

![Okno programu: wąż na matrycy LED sterowanej przez Arduino Uno](docs/okno.png)

Budujesz układ na ekranie, piszesz program na Arduino, ESP32 albo Raspberry Pi Pico i od razu widzisz, co się dzieje. Program powstał z myślą o samodzielnej nauce i o sprawdzeniu układu, zanim zaczniesz lutować.

## Pobieranie

1. Wejdź na stronę [ostatniego wydania](../../releases/latest) i pobierz `Szkicownik_Lab.zip`.
2. Rozpakuj archiwum i uruchom **Instalator Szkicownik Lab.exe**. Nie potrzebujesz uprawnień administratora.
3. Windows może pokazać okno „System Windows ochronił ten komputer”, bo program nie ma płatnego podpisu cyfrowego. Kliknij **Więcej informacji**, a potem **Uruchom mimo to**. Rób tak tylko z plikiem pobranym z tego repozytorium.

Przy pierwszym uruchomieniu program jest w języku systemu: polskim albo angielskim. Zmienisz go w Ustawieniach, w dziale **Język**.

Potrzebny jest Windows 10 lub 11 w wersji 64-bitowej. Nową wersję instalujesz na starą, a projekty i własne pliki zostają.

## Co potrafi

- **Układ na stole:** płytki stykowe, elementy, układy scalone, czujniki, silniki i wyświetlacze. Przewody program może ułożyć sam.
- **Program na płytce:** Arduino Uno, Nano i Mega, ESP32, ESP8266 i Raspberry Pi Pico, w Arduino C++ albo MicroPythonie. Plik `.hex` dla Arduino wykonuje emulator prawdziwego procesora AVR.
- **Pomiary:** mierniki, oscyloskop, wykresy w czasie, charakterystyki i częstotliwość, własne wzory, modele SPICE, temperatura i rozrzut elementów.
- **Schemat i płytka drukowana:** powstają z układu, eksport do Gerbera i KiCada.
- **Nauka:** samouczek, 60 ćwiczeń ze sprawdzaniem i 60 gotowych przykładów, w tym całe urządzenia i gry. Można też układać własne zadania i zestawy.
- **Diagnoza:** przycisk „Dlaczego nie działa?” szuka przyczyny w połączeniach i w programie.
- **Dokumenty:** instrukcja montażu krok po kroku, lista elementów i sprawozdanie do Worda.

| Schemat z tego samego układu | Ćwiczenia ze sprawdzaniem | Przykłady |
| --- | --- | --- |
| ![Widok schematu](docs/schemat.png) | ![Lista ćwiczeń](docs/cwiczenia.png) | ![Lista przykładów](docs/przyklady.png) |

## O czym warto wiedzieć

- Wyniki są przybliżone. Program służy do nauki i nie zastępuje pomiaru ani noty katalogowej. Nie projektuj w nim układów na 230 V.
- ESP32, ESP8266 i Pico działają w uproszczonym środowisku, więc nie każda biblioteka się uruchomi.
- Wi-Fi, MQTT i Bluetooth są udawane. Nic nie wychodzi poza komputer.
- Raz dziennie program sprawdza na GitHubie, czy jest nowa wersja. Możesz to wyłączyć w Ustawieniach. Bez internetu działa tak samo.
- Tworzenie własnych płytek jest na razie wyłączone, bo wymaga dopracowania.

## Zgłaszanie błędów

W programie kliknij ikonę dymku w prawym górnym rogu. Program zapisze jeden plik zip z opisem, projektem i danymi technicznymi. Dołącz go do nowego [zgłoszenia](../../issues). Zgłoszenia są publiczne, więc nie wpisuj w nich danych, których nie chcesz pokazywać.

## Licencja

Ta wersja programu jest **bezpłatna dla osób prywatnych**, na własny, niekomercyjny użytek: do nauki, hobby i domowych projektów.

**Szkoły, uczelnie, firmy i inne organizacje** muszą wcześniej uzgodnić używanie programu z autorem. To samo dotyczy prowadzenia zajęć, pracy zawodowej i zarabiania na programie. O zgodę możesz poprosić w [zgłoszeniu](../../issues).

Niezmienione kopie możesz przekazywać za darmo innym osobom prywatnym. Kod źródłowy nie jest publiczny. Kolejne wersje mogą mieć inne warunki. To nie jest licencja open source. Obowiązuje pełny tekst z pliku [LICENSE](LICENSE).

Składniki innych autorów mają własne licencje, w pliku [LICENCJE.txt](LICENCJE.txt): emulator AVR [avr8js](https://github.com/wokwi/avr8js) (MIT), czcionka Barlow Semi Condensed (SIL OFL 1.1), WebView2 Loader firmy Microsoft (BSD) i biblioteka uruchomieniowa mingw-w64 (ZPL 2.1).

Nazwy Arduino, Raspberry Pi, ESP32 i inne należą do ich właścicieli. Program nie jest z nimi związany.

## Autor

Michał Świerczyński. Program, razem z kodem, powstał z pomocą AI (Claude).
