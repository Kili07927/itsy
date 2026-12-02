# Itsy – Bill of materials

Prices are from my parts list in CHF (Nov 2026), converted at about **1.23 USD per CHF**. Every link goes straight to a product page; current shop prices can differ a bit from my list. Items marked *owned* I already have, so they are not in the total.

**Total to buy: CHF 795 ≈ $978** (plus CHF 20 of parts I already own → CHF 815 for the complete robot). The 3D printer (Creality K1C) is not included.

| Category | Parts | CHF | USD |
| --- | --- | ---: | ---: |
| Actuators | 3 | 315 | 387 |
| Electronics | 5 (+2 owned) | 39 | 48 |
| Sensors | 6 | 208 | 256 |
| Power | 11 | 135 | 166 |
| Charging dock | 5 | 38 | 47 |
| Mechanics | 3 (+1 owned) | 60 | 74 |
| **Total** | **33 (+3 owned)** | **795** | **≈ 978** |

## Actuators

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| Feetech ST3215 12 V 30 kg·cm serial bus servo | 19 | 16.00 | 304.00 | [AliExpress (RCmall)](https://www.aliexpress.com/item/1005008284773473.html) · alt. [Bastelgarage](https://www.bastelgarage.ch/st3215-30kg-serial-bus-servo-1-5087) | 18 + 1 spare. Pick the 12 V / 30 kg version. RCmall is a big Feetech reseller (no official Feetech store on AliExpress). |
| Waveshare Bus Servo Adapter (A) | 1 | 5.00 | 5.00 | [AliExpress](https://www.aliexpress.com/item/1005012794471621.html) | Half-duplex UART between ESP32 and servo bus. |
| Bus servo cables, 3-pin 5264 (10 pcs) | 1 | 6.00 | 6.00 | [AliExpress](https://www.aliexpress.com/item/1005008074862037.html) | One daisy-chain per leg + feeds to the distribution board. |

## Electronics

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| ESP32-S3 DevKitC-1 N16R8 | 1 | 7.00 | 7.00 | [AliExpress](https://www.aliexpress.com/item/1005013033169318.html) · alt. [Bastelgarage](https://www.bastelgarage.ch/esp32-s3-dev-kit-n16r8-development-board) | Choose the N16R8 variant (16 MB flash, 8 MB PSRAM). |
| SanDisk Extreme microSD 64 GB (A2) | 1 | 12.00 | 12.00 | [Digitec](https://www.digitec.ch/de/s1/product/sandisk-extreme-uhs-i-v30-64-gb-microsdxc-u3-uhs-i-speicherkarte-20932252) | Not AliExpress: too many fake cards. |
| Protoboard set, pin headers, resistors, terminals | 1 | 8.00 | 8.00 | [AliExpress](https://www.aliexpress.com/item/1005007129593182.html) | Distribution board, voltage divider for charge detection. |
| INA226 current sensor module | 2 | 3.00 | 6.00 | [AliExpress (pack of 2)](https://www.aliexpress.com/item/1005008660397215.html) | 1× in the body (battery), 1× in the dock (charge current). |
| OLED 0.96" SSD1306 I2C (eyes) | 2 | 3.00 | 6.00 | [AliExpress](https://www.aliexpress.com/item/1005007476502965.html) | Set one to 0x3D with the address jumper. |
| Raspberry Pi 4 (4 GB) | 1 | – | *owned* | – | |
| Heatsink + fan for Pi 4 | 1 | (5.00) | *owned* | – | Pi throttles in a closed body otherwise. |

## Sensors

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| BNO085 IMU | 1 | 25.00 | 25.00 | [AliExpress](https://www.aliexpress.com/item/1005010701346609.html) · alt. original [Adafruit at Digitec](https://www.digitec.ch/de/s1/product/adafruit-9-dof-orientation-imu-fusion-breakout-bno085-bno080-sensor-elektronikmodul-65262790) | Balance. Clones are common; the Adafruit board is the safe choice but costs more. |
| VL53L1X ToF sensor | 2(+4) | 4.00 | 8.00 | [AliExpress](https://www.aliexpress.com/item/1005011902203179.html) | 1× forward (steps), 1× down at an angle (edge detection). +4 optional, not in the total. |
| LDROBOT LD19 360° lidar | 1 | 60.00 | 60.00 | [AliExpress](https://www.aliexpress.com/item/1005012571938435.html) | Choose the LD19 variant. Map of the house. |
| Raspberry Pi Camera Module 3 Wide (120°) | 1 | 38.00 | 38.00 | [Digitec](https://www.digitec.ch/en/s1/product/raspberry-pi-camera-module-3-wide-angle-120-camera-electronics-modules-24041966) | Official module, clones often have driver trouble. |
| ReSpeaker USB Mic Array v2.0 | 1 | 73.00 | 73.00 | [RS Switzerland](https://ch.rs-online.com/web/p/entwicklungstools-sensorik/1743287) · alt. [OpenELAB](https://openelab.io/de/products/respeaker-usb-mic-array) | Direction of the voice. |
| Speaker + I2S amp MAX98357A | 1 | 4.00 | 4.00 | [AliExpress](https://www.aliexpress.com/item/1005010228868375.html) | |

## Power

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| Molicel P42A 21700 Li-ion cell | 6 | 8.00 | 48.00 | [akkuteile.de](https://www.akkuteile.de/en/molicel-inr21700-p42a-4200mah-30a-to-max-45a-li-ion-battery-3-6v-3-7v_100813_2558) | 3S2P, all from one batch. Not AliExpress (fake cells = fire risk). |
| Daly BMS 3S 40 A with balancer | 1 | 8.00 | 8.00 | [AliExpress](https://www.aliexpress.com/item/1005012468767260.html) | Choose 3S Li-ion, 40 A. |
| Inline blade fuse holder 30 A (+ 30 A fuse) | 1 | 8.00 | 8.00 | [Conrad](https://www.conrad.ch/de/p/tru-components-tc-9067936-kfz-sicherungshalter-passend-fuer-sicherungen-flachsicherung-standard-30-a-32-v-dc-1-st-2266984.html) | Main fuse, right at the battery. |
| Buck converter Mini560 5 V 5 A with EN pin (Pi) | 1 | 4.00 | 4.00 | [AliExpress](https://www.aliexpress.com/item/1005007792169467.html) | EN pin so the ESP32 can switch the Pi off. |
| Buck converter mini 3 A (ESP32 + sensors) | 1 | 3.00 | 3.00 | [AliExpress](https://www.aliexpress.com/item/1005007823599024.html) | Input must take 12.6 V. |
| Copper sheet 400 × 200 × 0.5 mm | 1 | 10.00 | 10.00 | [Conrad](https://www.conrad.ch/de/p/kupfer-blech-l-x-b-400-mm-x-200-mm-0-5-mm-1-st-297496.html) | Contacts of the screw-on battery box. |
| Silicone wire 14/18 AWG + XT60 connectors | 1 | 25.00 | 25.00 | [Wire (AliExpress)](https://www.aliexpress.com/item/1005012986668617.html) · [Amass XT60H (AliExpress)](https://www.aliexpress.com/item/1005007299555986.html) | |
| Anti-spark main switch (Autoro AS100) | 1 | 10.00 | 10.00 | [AliExpress](https://www.aliexpress.com/item/1005010487464071.html) | Emergency stop. 100 A, so plenty of margin. |
| Buffer capacitor Panasonic FR 2200 µF / 25 V | 1 | 3.00 | 3.00 | [Conrad](https://www.conrad.ch/de/p/panasonic-eeu-fr1e222s-elektrolyt-kondensator-radial-bedrahtet-7-5-mm-2200-f-25-v-20-o-16-mm-1-st-1476125.html) | Low ESR, catches servo current peaks. |
| Fuse block, 8-way, blade fuses | 1 | 10.00 | 10.00 | [AliExpress](https://www.aliexpress.com/item/1005010439439234.html) | Also the + distribution: 6 legs, 2 buck converters. LED shows a blown fuse. |
| Blade fuse assortment (incl. 3 A and 7.5 A) | 1 | 6.00 | 6.00 | [AliExpress](https://www.aliexpress.com/item/1005012049669286.html) | 7.5 A per leg chain, 3 A per buck converter. |

## Charging dock

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| Li-ion charger 12.6 V / 3 A (3S) | 1 | 22.00 | 22.00 | [akkuteile.de](https://www.akkuteile.de/en/fuyuang-10-8v-11-1v-12-6v-li-ion-charger-3s-dc-plug-5-5mm-2-1mm_400615_2377) | Brand charger with safety marks, it charges unattended. |
| Pogo pins / spring contacts | 1 | 3.00 | 3.00 | [AliExpress](https://www.aliexpress.com/item/1005013497480107.html) | Centre (+) and ring (−), so direction doesn't matter. |
| Ideal diode module | 1 | 5.00 | 5.00 | [AliExpress](https://www.aliexpress.com/item/1005012865835436.html) | Belly contacts stay dead when not docked. |
| ESP32-C3 SuperMini | 1 | 3.00 | 3.00 | [AliExpress](https://www.aliexpress.com/item/1005008234672660.html) | Reads Itsy's data, drives the dock display. |
| OLED 1.3" SH1106 I2C | 1 | 5.00 | 5.00 | [AliExpress](https://www.aliexpress.com/item/1005006997755041.html) | Charge current, battery level, time. |

## Mechanics

| Part | Qty | CHF / pc | CHF | Link | Note |
| --- | ---: | ---: | ---: | --- | --- |
| PETG filament 1 kg (Creality Hyper PETG) | 2 | 22.00 | 44.00 | [Digitec](https://www.digitec.ch/de/s1/product/creality-hyper-petg-petg-1000-g-175-mm-filament-47934009) | Made for fast printers like my K1C. |
| Ball bearings, miniature (10 pcs) | 1 | 6.00 | 6.00 | [AliExpress](https://www.aliexpress.com/item/1005010572852102.html) | Servo counter bearings, size depends on the final leg design. |
| Heat-set inserts M2–M5 set + screws | 1 | 10.00 | 10.00 | [AliExpress](https://www.aliexpress.com/item/1005006472962973.html) | |
| TPU filament 1 kg (95A) | 1 | (15.00) | *owned* | – | Grippy feet for the stairs. |

| | CHF | USD |
| --- | ---: | ---: |
| **Total to buy** | **795.00** | **≈ 978** |
| Already owned (Pi 4, cooler, TPU) | 20.00 | ≈ 25 |
| **Complete robot** | **815.00** | **≈ 1002** |

Machine-readable version: [bom.csv](bom.csv).
