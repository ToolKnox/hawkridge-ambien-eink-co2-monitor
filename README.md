# Ambien E-Paper CO2 Monitor

![Ambien e-paper monitors showing CO2, temperature and humidity](images/cover.jpg)

A shelf-top air-quality monitor that shows CO2, temperature and humidity on a crisp 4.2 inch e-paper screen in a retro pixel font. It wakes up on a timer, measures, refreshes the screen and goes straight back to deep sleep, so two 18650 cells last for months (much longer without the CO2 sensor). Set it up from your phone through its own WiFi access point, then send every reading to Home Assistant over MQTT with automatic discovery, or run it completely offline as a display. The CO2 sensor can be recalibrated in fresh air from the web page.

Remix of [Ambien-ESP32](https://github.com/mcer12/Ambien-ESP32) by mcer12, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Files of the original project that this guide mentions (pictures, code, drawings) are in `source/upstream/` of this repository; the print files are in `print-files/`.

Ambien is a battery-powered CO2, temperature and humidity monitor with a 4.2 inch e-paper screen. The ESP32 sleeps almost all the time; it wakes on a timer, measures, refreshes the screen, optionally sends the values over MQTT and sleeps again. Original design, PCB, firmware and enclosure by mcer12.

### What you need

- The parts in the Bill of Material.
- The Ambien circuit board, ordered assembled (see step 1).
- Print files: `co2_bottom.3mf` (shell with two battery cradles), `co2_top.3mf` (front bezel with the two printed buttons) and `co2_holder.3mf` (stand).
- A computer with PlatformIO (VS Code extension or command line). On some computers the CH340 USB serial driver must be installed first.

### 1. Order the assembled board

The repository folder `pcb/` has everything a PCB assembly service needs: `Ambien_1.0_gerber.zip` (board, 93 x 90 mm), `Ambien_1.0_BOM.csv` (parts with LCSC numbers) and `Ambien_1.0_pickandplace.csv` (placement). Upload them to an assembly service that stocks LCSC parts. The assembled board carries the ESP32 module (ESP-WROOM-32), the CH340C USB serial chip, the USB-C socket, the TP4059 charger, the FS312F-G + FS8205 battery protection, the SHT30 temperature and humidity sensor, the 24-pin display connector and the two push buttons. The two push buttons sit on the other side of the board, so ask for assembly on both sides or solder them yourself.

Three parts are not in the assembly list and are fitted by hand: the CO2 module (U5), the two 18650 holders (BAT1, BAT2) and the display.

### 2. Fit the hand parts

1. Battery holders: place each SMD 18650 holder on BAT1 and BAT2 with its two locating pegs in the 3.5 mm holes. Check the polarity marks on the silkscreen (B+ and B-), then solder both large tabs with plenty of heat.
2. CO2 module: solder the 4-pin SCD40/SCD41 module into U5. The module pins are GND, VCC, SCL, SDA, the same order as the U5 pads (GND, 3V3, SCL, SDA). Check the labels on your module before soldering. The CO2 sensor is optional: without it the firmware shows a large temperature and humidity layout.
3. Display: open the latch of the 24-pin FPC connector, slide the e-paper flex cable in fully and straight, and close the latch. The panel must be a 4.2 inch 400 x 300 black and white SSD1683 panel with a centred 24-pin flex (HINK-E042A13-A0 or GDEY042T81); the firmware uses the GxEPD2 driver `GxEPD2_420_GDEY042T81` (`src/eink_fns.cpp` line 7).

### 3. Flash the firmware

1. Download the repository and open it in PlatformIO. All libraries download automatically (`platformio.ini`: GxEPD2, SparkFun SCD4x, Sensirion SHT3x, ArduinoJson, PixelFonts, PubSubClient).
2. Connect the board with a USB-C data cable and run `pio run -t upload` (environment `esp32dev`).
3. Uploading new firmware later keeps your settings (they are stored in `/config.json` on the flash file system).

### 4. Batteries

- The board takes two 18650 Li-ion cells in parallel through the two holders. Use two flat-top cells of the same type and charge level; never mix a full and an empty cell.
- Charge through the USB-C socket. The two small LEDs on the board show charging and full.
- The board reads the battery through a 2:1 divider on GPIO34, so the screen and MQTT show the cell voltage (4.2 V full).

### 5. First setup

1. Insert the cells (or plug in USB). With no settings yet the device starts a setup Wi-Fi network named `Ambien_XXXX` (open, no password).
2. Connect your phone or computer to it. The setup page opens by itself; if not, browse to http://192.168.0.1.
3. Enter your Wi-Fi, pick the wake interval (default 30 minutes), optionally fill in MQTT, then press Save and reboot.
4. With the CO2 sensor the screen says the first reading comes in about 3 minutes: the sensor warms up for 3 minutes before every reading while the ESP32 sleeps.
5. No Wi-Fi wanted? Press the right button (OFFLINE MODE) on the First run screen.

To change settings later, press the left button (AP MODE: the setup network again) or the right button (LOCAL SERVER: the same page on your own network, the address is on the screen). Each session ends after 10 minutes or with SLEEP.

### 6. Home Assistant and MQTT

- Every wake-up publishes one message to `<topic>/state`, for example `{"temperature":23.5,"humidity":45,"co2":812,"battery":4.05}`. The default topic is `ambien/ambien_xxxx`.
- Tick Register in Home Assistant on the setup page. On the next wake-up the device publishes a retained discovery message and appears in Home Assistant with temperature, humidity, CO2 and battery sensors. The sensors show unavailable after 2 hours without a reading.

### 7. Calibrate the CO2 sensor

Automatic self-calibration is switched off because it drifts on a device that sleeps indoors. Instead, take the monitor to fresh outdoor air, open the setup page, open the CO2 sensor calibration page (address `/calibrate`) and arm it, then leave the server with the SLEEP button. The device recalibrates to about 430 ppm during its next measurement on battery, then shows Calibrated; the first corrected reading follows 3 minutes later. Keep it in the fresh air until then.

### 8. Assemble the case

1. Print the three parts in PLA (all flat, no supports needed for the shell and stand in normal orientation).
2. Lay the board in the shell with the battery holders down in the two battery cradles and the USB-C socket at the shell's port opening.
3. Lay the e-paper panel on the board's display side and route the flex so it is not kinked.
4. Put the front bezel on: the two printed buttons must sit over the two push buttons on the board. Press it home evenly.
5. Stand the finished monitor in the printed holder.

### Troubleshooting

- Screen stays blank or grey: re-seat the flex cable and check the latch; a panel with a different controller will not work with this driver.
- No CO2 value: check the four U5 joints and the pin order; disable the CO2 sensor on the setup page if you built without it.
- No connection screen: the saved Wi-Fi was not reachable; it retries at the next interval, or press TRY AGAIN.
- Buttons do nothing: check the two push buttons on the board and that the bezel buttons touch them.
- Upload fails: use a data cable, install the CH340 driver, pick the right serial port.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-ambien-eink-co2-monitor/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=ambien-eink-co2-monitor)
- [Bill of Material (PDF)](docs/Ambien%20E-Paper%20CO2%20Monitor%20%28ESP32%2C%20battery%29%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Ambien%20E-Paper%20CO2%20Monitor%20%28ESP32%2C%20battery%29%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the shell, the front bezel with the printed buttons and the stand (3MF), unchanged from the original.
- `source/upstream/` - the original Ambien-ESP32 repository at commit `0a9686ca28aea98bbedb8016f6d9dad80c30d39b`: firmware under `src/` and `lib/` (PlatformIO, `platformio.ini`), tests under `test/`, tools under `tools/`, the enclosure files under `enclosure/`, the PCB files (EasyEDA source, Gerbers, parts list, placement file) under `pcb/`, photos and screenshots under `images/`, README and the GNU GPL v3 `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: mcer12, Ambien-ESP32 - https://github.com/mcer12/Ambien-ESP32 (commit `0a9686ca28aea98bbedb8016f6d9dad80c30d39b`).

Licensed under the GNU General Public License v3.0 - see `LICENSE` (the full upstream licence text, also kept at `source/upstream/LICENSE`).

Changes in this repository: a new build guide and Bill of Material, and the print files collected in `print-files/`. The firmware, PCB and enclosure files are unchanged.
