<img src="docs/naglowek.en.svg" width="100%" alt="Szkicownik Lab, an electronics simulator for Windows">

You build a circuit on the screen, write a program for an Arduino, ESP32 or Raspberry Pi Pico and see at once what happens. The program was made for self-study and for checking a circuit before you start soldering.

<a href="https://github.com/halSMic/szkicownik-lab/releases/latest"><img src="docs/pobierz.en.svg" height="44" alt="Download for Windows"></a>

[Polski](README.md) | **English**

![Program window: a snake on an LED matrix controlled by an Arduino Uno](docs/okno.en.png)

## One circuit, six views

A knob changes the brightness of an LED. Every picture shows the same circuit, from the wires to the finished PCB.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/w-uklad.en.png" width="100%" alt="Arduino Uno, a breadboard, an LED and a potentiometer"><br><b>Circuit</b><br>Breadboards, components, ICs, sensors, motors and displays. The program can arrange the wires by itself.</td>
    <td width="50%" valign="top"><img src="docs/w-program.en.png" width="100%" alt="Program editor and serial monitor"><br><b>Program</b><br>Arduino Uno, Nano and Mega, ESP32, ESP8266, Raspberry Pi Pico and micro:bit, in Arduino C++ or MicroPython. You can go through the program step by step.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/w-pomiar.en.png" width="100%" alt="Oscilloscope showing PWM pulses"><br><b>Measurements</b><br>Meters, an oscilloscope, plots over time, characteristics and frequency response.</td>
    <td width="50%" valign="top"><img src="docs/w-schemat.en.png" width="100%" alt="Schematic with voltages and currents"><br><b>Schematic</b><br>Made from the circuit, with voltages and currents.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/w-plytka.en.png" width="100%" alt="PCB layout"><br><b>PCB</b><br>Also made from the circuit. Save it to Gerber or KiCad.</td>
    <td width="50%" valign="top"><img src="docs/w-montaz.en.png" width="100%" alt="Assembly guide, step 8 of 12"><br><b>Assembly</b><br>A step-by-step guide: what to take and which hole it goes in.</td>
  </tr>
</table>

## Learning and finding mistakes

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/w-cwiczenia.en.png" width="100%" alt="List of exercises"><br><b>67 exercises</b><br>From lighting a bulb to designing a PCB. The program checks your solution.</td>
    <td width="50%" valign="top"><img src="docs/w-przyklady.en.png" width="100%" alt="List of examples"><br><b>74 ready examples</b><br>Including complete devices and games. You can change any of them.</td>
  </tr>
</table>

- **Custom boards** can be drawn from scratch or read from a photo. You place SMD parts with one click on a pad.
- **Communication:** a view of I2C, SPI and the serial port, with a hint why a module is silent.
- **Why isn't it working?** This button looks for the cause in the connections and in the program.
- **A tutorial** shows you around on the first start. You can also make your own exercises and sets.
- **Documents:** a parts list and a report for Word.
- **For the curious:** your own formulas on plots, SPICE models, temperature and the spread of part values. An emulator of a real AVR processor runs `.hex` files for Arduino.

## Download

1. From the [latest release](../../releases/latest) page download `Szkicownik_Lab.zip`.
2. Unpack the archive and run **Instalator Szkicownik Lab.exe** (the installer). You don't need administrator rights.
3. Windows may show “Windows protected your PC”, because the program has no paid digital signature. Click **More info**, then **Run anyway**. Do this only with a file downloaded from this repository.

On the first start the program uses your system language: Polish on a Polish system, English on any other. You can change it in Settings, in the **Language** section.

You need 64-bit Windows 10 or 11. Install a new version over the old one: your projects and files stay.

## Good to know

> [!WARNING]
> Results are approximate. The program is for learning and does not replace a measurement or a datasheet. Don't use it to design mains voltage circuits.

- The ESP32, ESP8266 and Pico run in a simplified environment, so not every library will run.
- Wi-Fi, MQTT and Bluetooth are simulated. Nothing leaves your computer.
- Once a day the program checks GitHub for a new version. When there is one, it installs it after one click. You can turn the check off in Settings. It works the same without the internet.
- The program can read your own board from a photo, but on dense boards the result needs correcting.
- The micro:bit works only with MicroPython. There are no block programs.
- Your files are next to the program in the `Libraries`, `Exercises`, `Examples` and `Parts` folders, in the `My own` subfolders.

## Reporting bugs

In the program click the speech bubble icon in the top right corner. The program saves one zip file with a description, the project and technical data. Attach it to a new [issue](../../issues). You can write in English or Polish. Issues are public, so don't enter anything you don't want to show.

## License

| Who | Terms |
| --- | --- |
| Private individuals | **Free**, for their own noncommercial use: learning, hobby and home projects |
| Schools, universities, companies and other organizations | By prior agreement with the author |
| Teaching classes, professional work, earning money with the program | By prior agreement with the author |

You can ask for consent in an [issue](../../issues).

You may pass on unmodified copies free of charge to other private individuals. The source code is not public. Later versions may have different terms. This is not an open source license. The full text in the [LICENSE](LICENSE) file applies: the Polish text is binding and an English translation follows it.

Components by other authors have their own licenses, in the [LICENSES.txt](LICENSES.txt) file: the AVR emulator [avr8js](https://github.com/wokwi/avr8js) (MIT), the Barlow Semi Condensed font (SIL OFL 1.1), the micro:bit font, images and tunes by the BBC, Lancaster University and the MicroPython authors (MIT), Microsoft's WebView2 Loader (BSD) and the mingw-w64 runtime library (ZPL 2.1).

The names Arduino, Raspberry Pi, ESP32 and others belong to their owners. The program is not affiliated with them.

## Author

Michał Świerczyński. The program, including its code and the English translation, was made with the help of AI (Claude).
