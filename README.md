# xiaozhi-diy-esp32s3

<img src="docs/01-reposo-portada.jpg" width="400" alt="La pantalla de la placa DIY con Xiaozhi en reposo: fondo celeste, la hora arriba, el icono del WiFi a la izquierda y una carita en el centro.">

**Español** · [English](README.en.md)

[xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) **de serie** (versión 2.6.0) para la placa DIY de
la [guía de montaje de Latiddo](https://latiddo.com/arma/): ESP32-S3 N16R8, pantalla ST7789 de
240 × 240, micrófono INMP441 y amplificador MAX98357A.

Es el firmware de xiaozhi tal cual, con el servidor de [xiaozhi.me](https://xiaozhi.me): solo cambian
los pines, la pantalla y los botones de volumen. No lleva nada de Latiddo.

- Idioma: español (es-ES).
- Palabra de activación: **«Hey Gigi»** (modelo `wn9l_heygigi_tts3` de ESP-SR).
- Botón principal (GPIO 0 o el BOOT de la placa): hablar. Al arrancar, entra en la configuración del WiFi.
- Vol + / Vol −: un toque, ±10; mantenido, volumen al máximo o silencio.

¿Quieres más (portal en el navegador, recordatorios, tiempo, Telegram, Home Assistant…)? Mira
[Latiddo](https://latiddo.com): el mismo montaje, con su propio firmware.

## Conexiones

Las mismas que en la [guía de montaje](https://latiddo.com/arma/).

| Pieza | Pin de la pieza | ESP32-S3 |
|---|---|---|
| Pantalla ST7789 | SCL (SCK, CLK) | GPIO 9 |
| | SDA (MOSI, SDI, DIN) | GPIO 8 |
| | RST (RES) | GPIO 13 |
| | DC (A0, RS) | GPIO 12 |
| | CS (solo las de 8 pines) | GPIO 11 (o GND) |
| | BL (BLK, LED) | GPIO 10 |
| | VCC / GND | 3V3 / GND |
| Micrófono INMP441 | SCK | GPIO 42 |
| | WS | GPIO 40 |
| | SD | GPIO 41 |
| | VDD | 3V3 (nunca 5V) |
| | GND y L/R | GND |
| Amplificador MAX98357A | DIN | GPIO 21 |
| | BCLK | GPIO 47 |
| | LRC | GPIO 48 |
| | VIN / GND | 5V / GND |
| Botón de hablar (opcional) | un lado / otro | GPIO 0 / GND |
| Vol + (opcional) | un lado / otro | GPIO 38 / GND |
| Vol − (opcional) | un lado / otro | GPIO 39 / GND |

## Grabarlo con esptool-js (desde el navegador)

Hace falta Chrome o Edge en un ordenador y un cable USB-C de datos.

1. Descarga `xiaozhi-diy-2.6.0-es-ES-heygigi.bin` de la última
   [versión publicada](https://github.com/latiddo/xiaozhi-diy-esp32s3/releases/latest) y comprueba su SHA-256 con `SHA256SUMS.txt`.
2. Abre [esptool-js](https://espressif.github.io/esptool-js/).
3. **Baudrate: 460800.**
4. Pulsa **Connect** y elige el puerto de la placa.
5. Pulsa **Erase Flash**, para que arranque como recién instalado (borra todo lo que hubiera).
6. En **Flash Address** pon `0x0`, elige el archivo y pulsa **Program**.
7. **Deja la pestaña visible mientras graba**: si cambias de pestaña o minimizas el navegador, la
   grabación puede cortarse a medias. Si pasa, vuelve a empezar desde el paso 4.
8. Al terminar, la placa se reinicia sola y arranca Xiaozhi: no hace falta desconectarla.

Después:

1. La placa abre un WiFi propio, `Xiaozhi-XXXX`. Conéctate desde el móvil y elige tu WiFi.
2. En la pantalla sale un código de 6 cifras: añade el dispositivo con ese código en tu cuenta de
   [xiaozhi.me](https://xiaozhi.me).

   <img src="docs/02-verificando-version.jpg" width="300" alt="La pantalla mientras el texto «Verificando nueva versión» se desplaza por arriba."> <img src="docs/03-codigo-6-cifras.jpg" width="300" alt="La pantalla en azul con un código de 6 cifras en un recuadro y, debajo, «Regístralo en xiaozhi.me › Agregar dispositivo».">
3. Di «Hey Gigi» y habla.

   <img src="docs/04-di-heygigi.jpg" width="300" alt="La pantalla en reposo con la hora, una carita y, abajo, el texto «Di «Heygigi» para despertarme».">

## Compilarlo tú

Parte de xiaozhi-esp32 en el commit
[`4de00aed`](https://github.com/78/xiaozhi-esp32/commit/4de00aed740595a8713b01f8332b9b2cf30685bc)
(versión 2.6.0) y de [ESP-IDF](https://docs.espressif.com/projects/esp-idf/) 6.1.

```sh
git clone https://github.com/latiddo/xiaozhi-diy-esp32s3.git
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
git checkout 4de00aed740595a8713b01f8332b9b2cf30685bc
git apply ../xiaozhi-diy-esp32s3/xiaozhi-diy.patch
python scripts/build.py bread-compact-wifi-lcd --language es-ES --wake-word wn9l_heygigi_tts3
```

El resultado es `build/merged-binary.bin`, que se graba en `0x0`.

El parche solo toca tres archivos de `main/boards/bread-compact-wifi-lcd/` (también están enteros en
[`board/bread-compact-wifi-lcd/`](board/bread-compact-wifi-lcd/)):

- `config.h`: los pines de la DIY (audio, pantalla, LED en GPIO 14, Vol + en GPIO 38 y Vol − en
  GPIO 39) y sin la lámpara de prueba (`LAMP_GPIO` sin pin).
- `config.json`: pantalla `CONFIG_LCD_ST7789_240X240_7PIN` en lugar de la de 240 × 320.
- `compact_wifi_board_lcd.cc`: los botones de volumen, con el mismo código que la placa
  `bread-compact-wifi` de xiaozhi.

Para otra palabra de activación, cambia `--wake-word` por otro modelo de la
[lista de ESP-SR](https://github.com/espressif/esp-sr#wake-word-engine).

## Licencias

- El código: licencia MIT, la de xiaozhi-esp32 ([LICENSE](LICENSE)). Todo el mérito es del proyecto
  [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) y de quienes lo hacen.
- El binario lleva además ESP-IDF, componentes de terceros, fuentes Noto y Montserrat, emojis de
  Noto Emoji y el modelo de ESP-SR de «Hey Gigi» (solo para chips de Espressif). Todos sus avisos
  están en `LICENSES.txt`, junto al binario en cada versión publicada.

xiaozhi y xiaozhi.me son de sus autores; este repositorio no tiene relación con ellos.

Guía paso a paso, con fotos: [Xiaozhi en un ESP32-S3: cómo instalarlo en español, paso a paso](https://latiddo.com/blog/xiaozhi-esp32-s3/).
