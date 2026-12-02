# Itsy – Bill of materials

Prices are from my parts list in CHF (Nov 2026), converted at about **1.23 USD per CHF**. Links marked *search* go to a shop search, because listings change often. Items marked *owned* I already have, so they are not in the total.

**Total to buy: CHF 795 ≈ $978** (plus CHF 20 of parts I already own → CHF 815 for the complete robot). The 3D printer (Creality K1C) is not included.

| Category | Parts | CHF | USD |
| --- | --- | ---: | ---: |
| Actuators | 3 | 315 | 387 |
| Electronics | 5 (+2 owned) | 39 | 48 |
| Sensors | 6 | 208 | 256 |
| Power | 12 | 135 | 166 |
| Charging dock | 5 | 38 | 47 |
| Mechanics | 3 (+1 owned) | 60 | 74 |
| **Total** | **34 (+3 owned)** | **795** | **≈ 978** |

## Actuators

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| Feetech ST3215 12 V 30 kg·cm serial bus servo | 19 | 16.00 | 304.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-feetech-sts3215-12v.html) · alt. [Bastelgarage](https://www.bastelgarage.ch/st3215-30kg-serial-bus-servo-1-5087) | 18 + 1 spare. Order from the official Feetech store only (fakes exist). |
| Waveshare Bus Servo Adapter (A) | 1 | 5.00 | 5.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-waveshare-bus-servo-adapter.html) | Half-duplex UART between ESP32 and servo bus. |
| Bus servo cables, 3-pin, assorted lengths | 1 | 6.00 | 6.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-feetech-servo-cable.html) | One daisy-chain per leg + feeds to the distribution board. |

## Electronics

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| ESP32-S3 DevKit N16R8 | 1 | 7.00 | 7.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-esp32-s3-devkitc-n16r8.html) · alt. [Bastelgarage](https://www.bastelgarage.ch/esp32-s3-dev-kit-n16r8-development-board) | Must be N16R8 (16 MB flash, 8 MB PSRAM). |
| microSD 64 GB (A2) | 1 | 12.00 | 12.00 | [Digitec (search)](https://www.digitec.ch/de/search?q=microSD%2064GB%20A2) | Not AliExpress: too many fake cards. |
| Protoboard, pin headers, resistors, terminals | 1 | 8.00 | 8.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-prototype-pcb-board.html) | Distribution board, voltage divider for charge detection. |
| INA226 current sensor module | 2 | 3.00 | 6.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-ina226-module.html) | 1× in the body (battery), 1× in the dock (charge current). |
| OLED 0.96" SSD1306 I2C (eyes) | 2 | 3.00 | 6.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-oled-0.96-ssd1306.html) | Order one 0x3C and one 0x3D. |
| Raspberry Pi 4 (4 GB) | 1 | – | *owned* | – | |
| Heatsink + fan for Pi 4 | 1 | (5.00) | *owned* | – | Pi throttles in a closed body otherwise. |

## Sensors

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| BNO085 IMU | 1 | 25.00 | 25.00 | [Bastelgarage (search)](https://www.bastelgarage.ch/index.php?route=product/search&search=BNO085) | Balance. |
| VL53L1X ToF sensor | 2(+4) | 4.00 | 8.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-vl53l1x.html) | 1× forward (steps), 1× down at an angle (edge detection). +4 optional, not in the total. |
| LDROBOT LD19 360° lidar | 1 | 60.00 | 60.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-ldrobot-ld19.html) | Map of the house. Price approx. |
| Raspberry Pi Camera Module 3 Wide (120°) | 1 | 38.00 | 38.00 | [Digitec](https://www.digitec.ch/en/s1/product/raspberry-pi-camera-module-3-wide-angle-120-camera-electronics-modules-24041966) | Official module, clones often have driver trouble. |
| ReSpeaker USB Mic Array v2.0 | 1 | 73.00 | 73.00 | [RS Switzerland](https://ch.rs-online.com/web/p/entwicklungstools-sensorik/1743287) · alt. [OpenELAB](https://openelab.io/de/products/respeaker-usb-mic-array) | Direction of the voice. Currently out of stock at RS. |
| Speaker + I2S amp MAX98357A | 1 | 4.00 | 4.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-max98357a.html) | |

## Power

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| Molicel P42A 21700 Li-ion cell | 6 | 8.00 | 48.00 | [akkuteile.de](https://www.akkuteile.de/en/molicel-inr21700-p42a-4200mah-30a-to-max-45a-li-ion-battery-3-6v-3-7v_100813_2558) | 3S2P, all from one batch. Not AliExpress (fake cells = fire risk). |
| BMS 3S 40 A with balancer | 1 | 8.00 | 8.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-daly-bms-3s-40a.html) | Brand like Daly, 40 A continuous. |
| Slow-blow fuse 30 A + holder | 1 | 8.00 | 8.00 | [Conrad (search)](https://www.conrad.ch/de/search.html?search=Sicherungshalter%2030A) | Main fuse, right at the battery. |
| Buck converter 5.1 V ≥ 5 A with EN pin (Pi) | 1 | 4.00 | 4.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-step-down-5v-5a.html) | EN pin so the ESP32 can switch the Pi off. |
| Buck converter 5 V / 1–2 A (ESP32 + sensors) | 1 | 3.00 | 3.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-mini-buck-converter-5v.html) | Input must take 12.6 V. |
| Copper / brass sheet 0.5–1 mm | 1 | 10.00 | 10.00 | [Conrad (search)](https://www.conrad.ch/de/search.html?search=Kupferblech) | Contacts of the screw-on battery box. |
| Silicone wire 14/18 AWG, XT60, connectors | 1 | 25.00 | 25.00 | [Conrad (search)](https://www.conrad.ch/de/search.html?search=Silikonkabel%2014%20AWG) | |
| Anti-spark main switch 3S ≥ 30 A | 1 | 10.00 | 10.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-anti-spark-switch.html) | Emergency stop. |
| Buffer capacitor 2200 µF / 25 V low ESR | 1 | 3.00 | 3.00 | [Conrad (search)](https://www.conrad.ch/de/search.html?search=Elko%202200%20uF%2025V%20low%20ESR) | Catches servo current peaks. Brand part (e.g. Panasonic FR). |
| Fuse block, 8-way, mini blade | 1 | 10.00 | 10.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-mini-blade-fuse-block-8-way.html) | Also the + distribution: 6 legs, 2 buck converters. |
| Mini blade fuses 7.5 A (set) | 1 | 3.00 | 3.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-mini-blade-fuse-7.5a.html) | One per leg chain. |
| Mini blade fuses 3 A (set) | 1 | 3.00 | 3.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-mini-blade-fuse-3a.html) | One per buck converter. |

## Charging dock

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| Li-ion charger 12.6 V / 3 A (3S) | 1 | 22.00 | 22.00 | [akkuteile.de](https://www.akkuteile.de/en/fuyuang-10-8v-11-1v-12-6v-li-ion-charger-3s-dc-plug-5-5mm-2-1mm_400615_2377) | Brand charger with safety marks, it charges unattended. |
| Pogo pins / spring contacts | 1 | 3.00 | 3.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-pogo-pin-connector.html) | Centre (+) and ring (−), so direction doesn't matter. |
| Ideal diode module (LM74700 or similar) | 1 | 5.00 | 5.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-ideal-diode-module.html) | Belly contacts stay dead when not docked. ≥ 5 A, ≥ 15 V. |
| ESP32-C3 SuperMini | 1 | 3.00 | 3.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-esp32-c3-supermini.html) | Reads Itsy's data, drives the dock display. |
| OLED 1.3" SH1106 I2C | 1 | 5.00 | 5.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-oled-1.3-sh1106.html) | Charge current, battery level, time. |

## Mechanics

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| PETG filament 1 kg | 2 | 22.00 | 44.00 | [Digitec (search)](https://www.digitec.ch/de/search?q=PETG%20Filament%201.75) | |
| Ball bearing set (servo counter bearings) | 1 | 6.00 | 6.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-miniature-ball-bearing-set.html) | |
| M2/M3 screws + heat-set inserts | 1 | 10.00 | 10.00 | [AliExpress (search)](https://www.aliexpress.com/w/wholesale-heat-set-insert-m3.html) | |
| TPU filament 1 kg (95A) | 1 | (15.00) | *owned* | – | Grippy feet for the stairs. |

| | CHF | USD |
| --- | ---: | ---: |
| **Total to buy** | **795.00** | **≈ 978** |
| Already owned (Pi 4, cooler, TPU) | 20.00 | ≈ 25 |
| **Complete robot** | **815.00** | **≈ 1002** |

Machine-readable version: [bom.csv](bom.csv).
