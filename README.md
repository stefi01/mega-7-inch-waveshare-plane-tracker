# Mega 7

Firmware for the Mega 7 desk tracker. Version 1.0.

The screen is a **Waveshare ESP32-S3-Touch-LCD-7**. It is 800 by 480, capacitive touch (GT911), with the CH422 lamp. This sketch is for that board. It is not the Home Field Scope sketch and it is not the Freenove 4.3 inch board.

It is a desk gadget. It is not FAA equipment and not for navigation. Planes, ships, the map, and the weather all come in over 2.4 GHz Wi-Fi.

## If you bought one

The tracker must already be on Wi-Fi.

1. On the screen: **SETUP → ABOUT**
2. Tap **CHECK**
3. If a newer version is listed, tap **INSTALL**
4. Leave the USB power connected until it reboots

The screen reads these two files from this repository:

- https://raw.githubusercontent.com/stefi01/mega-7-inch-waveshare-plane-tracker/main/ota/version_ws.txt
- https://raw.githubusercontent.com/stefi01/mega-7-inch-waveshare-plane-tracker/main/ota/ws7.bin

This repository stays public so CHECK and INSTALL can reach those files.

The buyer manual is `Mega 7 User Manual.pdf`.

## Screen

Waveshare ESP32-S3-Touch-LCD-7.

- 7 inch, 800×480
- Capacitive touch, GT911, address 0x5D, SDA 8, SCL 9, INT 4
- Lamp is CH422 bit 2. It stays on. LOW and MED shade the colors. They do not pulse the lamp.
- USB cable in the socket marked UART. The board switch sits on UART1 for an upload.

## Arduino Tools menu

Board package: esp32 by Espressif Systems (this build used 3.3.12).

Board: **ESP32S3 Dev Module**

Change these. The rest can stay at the defaults listed under them.

| Tools item | Set it to |
| --- | --- |
| Board | ESP32S3 Dev Module |
| PSRAM | OPI PSRAM |
| Flash Size | 16MB (128Mb). Use 8MB only on the cheaper Waveshare board that actually has 8MB. |
| USB CDC On Boot | Disabled on this Waveshare board |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS). On an 8MB board use 8M with spiffs (3MB APP/1.5MB SPIFFS). |
| Upload Speed | 921600 |
| USB Mode | Hardware CDC and JTAG |
| USB Firmware MSC On Boot | Disabled |
| USB DFU On Boot | Disabled |
| Upload Mode | UART0 / Hardware CDC |
| CPU Frequency | 240MHz (WiFi) |
| Flash Mode | QIO 80MHz |
| Core Debug Level | None |
| Erase All Flash Before Sketch Upload | Disabled |
| JTAG Adapter | Disabled |
| Arduino Runs On | Core 1 |
| Events Run On | Core 1 |
| Zigbee Mode | Disabled |

Do not pick ESP32 Dev Module, ESP32-S2, or a Freenove board. PSRAM off or a 4MB flash setting leaves the picture blank or white.

Port is the COM port in Device Manager. On the shop computer that is COM12.

Upload: slide the switch to UART1, cable in the UART socket, do not hold BOOT, click Upload, then press RESET once.

INSTALL from the screen needs a second app slot. If ABOUT says `USB once: 16M 3MB APP/OTA`, the chip was flashed with a partition that has no update slot. Flash once from USB with a 16MB scheme that has an OTA app, then later updates can install from the screen.

## What is in this repo

| Path | What it is |
| --- | --- |
| `sketch/mega_7/mega_7.ino` | The sketch to compile |
| `sketch/mega_7/iss_world.h` | ISS earth picture, same folder as the sketch |
| `sketch/mega_7/mega_7.ino.esp32s3.bin` | The 1.0 binary exported from Arduino |
| `ota/version_ws.txt` | One line, `1.0`, the version CHECK compares |
| `ota/ws7.bin` | The same 1.0 binary, the file INSTALL writes |
| `Mega 7 User Manual.pdf` | Buyer manual |
| `LIBRARIES.txt` | Library Manager names |
| `EXAMPLES.txt` | Board and library demos the pins and jpeg decode came from |
| `stl files/` | Case and stand |
| `settings to upload.txt` | The same Tools list, as plain text |
| `CATCH-UP.txt` | Where version 1.0 left off |

## Libraries

Install only the three in `LIBRARIES.txt`: GFX Library for Arduino (Moon), ArduinoJson (Benoit Blanchon), and TJpg_Decoder (Bodmer). Wi-Fi, HTTP, Preferences, and Wire come with the esp32 package.

## Publish a later version

1. Change `HFS_VER` in the sketch and put that same text in `ota/version_ws.txt`.
2. Arduino: Sketch → Export compiled Binary.
3. Replace `ota/ws7.bin` and `sketch/mega_7/mega_7.ino.esp32s3.bin` with that binary.
4. Push `main`.
