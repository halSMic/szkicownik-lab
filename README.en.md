<p align="center"><img src="docs/ikona.svg" width="96" alt=""></p>
<h1 align="center">Szkicownik Lab</h1>
<p align="center">An electronics simulator for Windows, in English and Polish. Works without the internet.</p>
<p align="center"><a href="README.md">Polski</a> · <b>English</b></p>

![Program window: a snake on an LED matrix controlled by an Arduino Uno](docs/okno.en.png)

You build a circuit on the screen, write a program for an Arduino, ESP32 or Raspberry Pi Pico and see at once what happens. The program was made for self-study and for checking a circuit before you start soldering.

## Download

1. Go to the [latest release](../../releases/latest) and download `Szkicownik_Lab.zip`.
2. Unpack the archive and run **Instalator Szkicownik Lab.exe** (the installer). You don't need administrator rights.
3. Windows may show “Windows protected your PC”, because the program has no paid digital signature. Click **More info**, then **Run anyway**. Do this only with a file downloaded from this repository.

On the first start the program uses your system language: Polish on a Polish system, English on any other. You can change it in Settings, in the **Language** section.

You need 64-bit Windows 10 or 11. Install a new version over the old one: your projects and files stay.

## What it can do

- **Circuit in the workspace:** breadboards, components, ICs, sensors, motors and displays. The program can arrange the wires by itself.
- **Program on the board:** Arduino Uno, Nano and Mega, ESP32, ESP8266 and Raspberry Pi Pico, in Arduino C++ or MicroPython. An emulator of a real AVR processor runs `.hex` files for Arduino.
- **Measurements:** meters, an oscilloscope, plots over time, characteristics and frequency response, your own formulas, SPICE models, temperature and the spread of part values.
- **Schematic and PCB:** made from the circuit, with export to Gerber and KiCad.
- **Learning:** a tutorial, 60 exercises that are checked for you and 60 ready examples, including complete devices and games. You can also make your own exercises and sets.
- **Diagnosis:** the “Why isn't it working?” button looks for the cause in the connections and in the program.
- **Documents:** a step-by-step assembly guide, a parts list and a report for Word.

| Schematic of the same circuit | Exercises that are checked for you | Examples |
| --- | --- | --- |
| ![Schematic view](docs/schemat.en.png) | ![List of exercises](docs/cwiczenia.en.png) | ![List of examples](docs/przyklady.en.png) |

## Good to know

- Results are approximate. The program is for learning and does not replace a measurement or a datasheet. Don't use it to design mains voltage circuits.
- The ESP32, ESP8266 and Pico run in a simplified environment, so not every library will run.
- Wi-Fi, MQTT and Bluetooth are simulated. Nothing leaves your computer.
- Once a day the program checks GitHub for a new version. You can turn this off in Settings. It works the same without the internet.
- Creating custom boards is turned off for now, because it needs more work.
- The folders next to the program have Polish names: `Biblioteki` (libraries), `Zadania` (exercises), `Przykłady` (examples), `Elementy` (parts) and `Własne` (your own).

## Reporting bugs

In the program click the speech bubble icon in the top right corner. The program saves one zip file with a description, the project and technical data. Attach it to a new [issue](../../issues). You can write in English or Polish. Issues are public, so don't enter anything you don't want to show.

## License

This version of the program is **free for private individuals**, for their own noncommercial use: learning, hobby and home projects.

**Schools, universities, companies and other organizations** need to agree its use with the author in advance. The same applies to teaching classes, professional work and earning money with the program. You can ask for consent in an [issue](../../issues).

You may pass on unmodified copies free of charge to other private individuals. The source code is not public. Later versions may have different terms. This is not an open source license. The full text in the [LICENSE](LICENSE) file applies: the Polish text is binding and an English translation follows it.

Components by other authors have their own licenses, in the [LICENSES.txt](LICENSES.txt) file: the AVR emulator [avr8js](https://github.com/wokwi/avr8js) (MIT), the Barlow Semi Condensed font (SIL OFL 1.1), Microsoft's WebView2 Loader (BSD) and the mingw-w64 runtime library (ZPL 2.1).

The names Arduino, Raspberry Pi, ESP32 and others belong to their owners. The program is not affiliated with them.

## Author

Michał Świerczyński. The program, including its code and the English translation, was made with the help of AI (Claude).
