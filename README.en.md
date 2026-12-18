# xiaozhi-diy-esp32s3

<img src="docs/01-reposo-portada.jpg" width="400" alt="The display of the DIY board with Xiaozhi idle: light blue background, the time at the top, the WiFi icon on the left and a small face in the middle.">

[Español](README.md) · **English**

**Stock** [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) (version 2.6.0) for the DIY board of
the [Latiddo build guide](https://latiddo.com/arma/) (in Spanish): ESP32-S3 N16R8, 240 × 240 ST7789
display, INMP441 microphone and MAX98357A amplifier.

It is xiaozhi's firmware as it is, with the [xiaozhi.me](https://xiaozhi.me) server: only the pins,
the display and the volume buttons change. There is nothing from Latiddo in it.

- Language: Spanish (es-ES).
- Wake word: **"Hey Gigi"** (ESP-SR model `wn9l_heygigi_tts3`).
- Main button (GPIO 0 or the board's BOOT): talk. While starting up, it opens the WiFi setup.
- Vol + / Vol −: a press, ±10; held, maximum volume or mute.

Want more (a portal in the browser, reminders, weather, Telegram, Home Assistant…)? Have a look at
[Latiddo](https://latiddo.com): the same build, with its own firmware.

## Wiring

The same as in the [build guide](https://latiddo.com/arma/).

| Part | Part pin | ESP32-S3 |
|---|---|---|
| ST7789 display | SCL (SCK, CLK) | GPIO 9 |
| | SDA (MOSI, SDI, DIN) | GPIO 8 |
| | RST (RES) | GPIO 13 |
| | DC (A0, RS) | GPIO 12 |
| | CS (8-pin displays only) | GPIO 11 (or GND) |
| | BL (BLK, LED) | GPIO 10 |
| | VCC / GND | 3V3 / GND |
| INMP441 microphone | SCK | GPIO 42 |
| | WS | GPIO 40 |
| | SD | GPIO 41 |
| | VDD | 3V3 (never 5V) |
| | GND and L/R | GND |
| MAX98357A amplifier | DIN | GPIO 21 |
| | BCLK | GPIO 47 |
| | LRC | GPIO 48 |
| | VIN / GND | 5V / GND |
| Talk button (optional) | one side / other | GPIO 0 / GND |
| Vol + (optional) | one side / other | GPIO 38 / GND |
| Vol − (optional) | one side / other | GPIO 39 / GND |

## Flashing it with esptool-js (in the browser)

You need Chrome or Edge on a computer and a USB-C data cable.

1. Download `xiaozhi-diy-2.6.0-es-ES-heygigi.bin` from the latest
   [release](https://github.com/latiddo/xiaozhi-diy-esp32s3/releases/latest) and check its SHA-256 against `SHA256SUMS.txt`.
2. Open [esptool-js](https://espressif.github.io/esptool-js/).
3. **Baudrate: 460800.**
4. Click **Connect** and choose the board's port.
5. Click **Erase Flash**, so it starts as a fresh install (it erases everything on it).
6. Set **Flash Address** to `0x0`, choose the file and click **Program**.
7. **Keep the tab visible while it flashes**: if you switch tabs or minimise the browser, flashing
   can stop halfway. If that happens, start again from step 4.
8. When it is done, the board restarts on its own and boots Xiaozhi: no need to unplug it.

Then:

1. The board opens its own WiFi, `Xiaozhi-XXXX`. Connect to it from your phone and choose your WiFi.
2. A 6-digit code shows on the display: add the device with that code in your
   [xiaozhi.me](https://xiaozhi.me) account.

   <img src="docs/02-verificando-version.jpg" width="300" alt="The display while the text «Verificando nueva versión» (checking for a new version) scrolls across the top."> <img src="docs/03-codigo-6-cifras.jpg" width="300" alt="The display in blue with a 6-digit code in a box and, below it, «Regístralo en xiaozhi.me › Agregar dispositivo» (register it at xiaozhi.me › Add device).">
3. Say "Hey Gigi" and talk.

   <img src="docs/04-di-heygigi.jpg" width="300" alt="The idle display with the time, a small face and, at the bottom, the text «Di «Heygigi» para despertarme» (say Heygigi to wake me up).">

## Building it yourself

It starts from xiaozhi-esp32 at commit
[`4de00aed`](https://github.com/78/xiaozhi-esp32/commit/4de00aed740595a8713b01f8332b9b2cf30685bc)
(version 2.6.0), with [ESP-IDF](https://docs.espressif.com/projects/esp-idf/) 6.1.

```sh
git clone https://github.com/latiddo/xiaozhi-diy-esp32s3.git
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
git checkout 4de00aed740595a8713b01f8332b9b2cf30685bc
git apply ../xiaozhi-diy-esp32s3/xiaozhi-diy.patch
python scripts/build.py bread-compact-wifi-lcd --language es-ES --wake-word wn9l_heygigi_tts3
```

The result is `build/merged-binary.bin`, flashed at `0x0`.

The patch only changes three files in `main/boards/bread-compact-wifi-lcd/` (they are also here in
full, in [`board/bread-compact-wifi-lcd/`](board/bread-compact-wifi-lcd/)):

- `config.h`: the DIY pins (audio, display, LED on GPIO 14, Vol + on GPIO 38 and Vol − on GPIO 39),
  and no test lamp (`LAMP_GPIO` with no pin).
- `config.json`: the `CONFIG_LCD_ST7789_240X240_7PIN` display instead of the 240 × 320 one.
- `compact_wifi_board_lcd.cc`: the volume buttons, with the same code as xiaozhi's
  `bread-compact-wifi` board.

For another wake word, set `--wake-word` to another model from the
[ESP-SR list](https://github.com/espressif/esp-sr#wake-word-engine).
For English, use `--language en-US`.

## Licenses

- The code: MIT License, the one of xiaozhi-esp32 ([LICENSE](LICENSE)). All the credit goes to the
  [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) project and the people who make it.
- The binary also contains ESP-IDF, third-party components, the Noto and Montserrat fonts, Noto Emoji
  images and the ESP-SR "Hey Gigi" model (for Espressif chips only). All their notices are in
  `LICENSES.txt`, next to the binary in each release.

xiaozhi and xiaozhi.me belong to their authors; this repository is not affiliated with them.

Step-by-step guide with photos (in Spanish): [Xiaozhi en un ESP32-S3: cómo instalarlo en español, paso a paso](https://latiddo.com/blog/xiaozhi-esp32-s3/).
