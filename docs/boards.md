# Boards

The firmware runs on boards built on the ESP32, ESP32-S3, ESP32-C3, ESP32-C5, ESP32-C6, ESP32-H2, and ESP8266.
A board with a preset is set up in one step on the [install page](https://cheerlights.github.io/cheerlights-firmware/) or with `board <name>` in the console.
Any other board with one of these chips works too: you tell it where its LEDs are ([Wire your own](configure.md#wire-your-own)).

## Tested on the real board

| Board | Chip | Preset | Light | Button |
|---|---|---|---|---|
| Adafruit Sparkle Motion Stick | ESP32 | `sparkle-stick` | Its own NeoPixel, on GPIO 18 | GPIO 0 |
| Espressif ESP32-H2-DevKitM-1, the "Super Mini" package | ESP32-H2 | `h2-devkitm` | 1 LED on GPIO 8, over Bluetooth only | GPIO 9 |
| LilyGO T-Display | ESP32 | `tdisplay` | Its 1.14 inch screen, backlight cap 200 | GPIO 35, next animation; GPIO 0 shows the info card |
| Waveshare ESP32-S3-Matrix | ESP32-S3 | `s3-matrix` | 64 LEDs on GPIO 14, rows of 8, RGB, cap 16 | GPIO 0 |
| Wemos D1 mini with the LOLIN RGB LED shield | ESP8266 | `d1-mini-rgb7` | 7 LEDs on GPIO 2 (D4), over Wi-Fi only | none |

## Presets not yet run on the real board

These come from the maker's schematic or documentation and have been built, not run.
If the colors look wrong on one, set the board up with [Wire your own](configure.md#wire-your-own) instead.

| Board | Chip | Preset | Light | Button |
|---|---|---|---|---|
| Espressif ESP32-S3-DevKitC-1 v1.1 | ESP32-S3 | `s3-devkitc` | 1 LED on GPIO 38 | GPIO 0 |
| Espressif ESP32-S3-DevKitC-1 v1.0 | ESP32-S3 | `s3-devkitc-v1.0` | 1 LED on GPIO 48 | GPIO 0 |
| Waveshare ESP32-S3-Zero | ESP32-S3 | `s3-zero` | 1 LED on GPIO 21, RGB | GPIO 0 |
| M5Stack AtomS3 Lite | ESP32-S3 | `atoms3-lite` | 1 LED on GPIO 35 | GPIO 41 |
| Espressif ESP32-C3-DevKitM-1 | ESP32-C3 | `c3-devkitm` | 1 LED on GPIO 8 | GPIO 9 |
| Waveshare ESP32-C3-Zero | ESP32-C3 | `c3-zero` | 1 LED on GPIO 10, RGB | GPIO 9 |
| GLEDOPTO WLED ESP32 Mini, ESP32-C3 version | ESP32-C3 | `gledopto-c3` | 50 LEDs on GPIO 10, RGB | GPIO 9 |
| Espressif ESP32-C5-DevKitC-1 | ESP32-C5 | `c5-devkitc` | 1 LED on GPIO 27 | GPIO 28 |
| Espressif ESP32-C6-DevKitC-1 | ESP32-C6 | `c6-devkitc` | 1 LED on GPIO 8 | GPIO 9 |
| Waveshare ESP32-C6-Zero | ESP32-C6 | `c6-zero` | 1 LED on GPIO 8, RGB | GPIO 9 |
| M5Stack ATOM Lite | ESP32 | `atom-lite` | 1 LED on GPIO 27 | GPIO 39 |
| M5Stack ATOM Matrix | ESP32 | `atom-matrix` | 25 LEDs on GPIO 27, rows of 5, cap 20 | GPIO 39 |
| Wemos D1 mini with the WS2812B RGB shield (the CheerOrb's) | ESP8266 | `d1-mini-rgb1` | 1 LED on GPIO 4 (D2), over Wi-Fi only | none |

Color order is GRB unless a table says RGB, and the brightness cap is 64 unless it says otherwise.
The ATOM Matrix cap of 20 follows M5Stack's advice for that board's LEDs.

## Any other board

| Chip | Gets the color over |
|---|---|
| ESP32, ESP32-S3, ESP32-C3, ESP32-C5, ESP32-C6 | Bluetooth from the app, or Wi-Fi |
| ESP32-H2 | Bluetooth only: it has no Wi-Fi |
| ESP8266 | Wi-Fi only: it has no Bluetooth |

The install page picks the image for the chip, then lights each free pin in turn until you say your LEDs are lit.
The ESP32-S2 and the other chips missing from this table have no image.

## Adding a board

A new preset is a line in `lib/device/device.cpp` and a row in this file ([Add a board](building.md#add-a-board)).
It moves to the tested table only after it has run on the real board.
