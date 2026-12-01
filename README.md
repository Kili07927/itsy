# Itsy – a stair-climbing pet spider robot

![Itsy – simulation](docs/images/itsy_sim_title.png)

Itsy is a 6-legged, 18-servo hexapod that roams the house like a pet: it maps the rooms with lidar, recognizes people and our cat, answers when you say "Itsy", climbs real stairs and drives itself to its charging dock when the battery runs low.

![Itsy running the obstacle course in the MuJoCo simulation (real time)](docs/images/itsy_parcours.gif)

*Current state after just 1 day of training in the simulation – still far from perfect, it will keep learning. It isnt learning everything from scratch but building up from my code.*

![Itsy running the obstacle course on day 2 of training (real time)](docs/images/itsy_parcours_day2.gif)

*Day 2: new legs (v2) and the real servo speed limit of the ST3215 (~4.7 rad/s) in the simulation. Best obstacle course time went from 34–38 s down to 18.9 s, without falling once.*

### Stairs: old vs. new gait

| Old: fast ripple gait (code of 25.11., real time) | New: careful step-by-step gait (3× speed) |
| --- | --- |
| ![Old stair gait](docs/images/itsy_stairs_old.gif) | ![New stair gait](docs/images/itsy_stairs_new.gif) |

*Left: the old gait gets up mixed stairs up to 17.5 cm (up and down) in about 50 s, but it wobbles a lot and bangs its body and legs into the steps. Right: my new stair gait, rebuilt from scratch: one leg at a time, it plans every move on its own model of the stairs, only touches with the foot tips and always keeps the center of mass over the other feet. It is much slower on purpose – on a real robot falling down the stairs is not an option. Training currently at 14 cm steps, the goal is 17.5 cm (real house stairs).*

![Itsy leg render with dimensions: coxa 60 mm, femur 157 mm, tibia 256 mm](docs/images/leg_render_dimensions.png)

| Side | Top | Top, coxa at −75° |
| --- | --- | --- |
| ![Leg side view](docs/images/leg_side.png) | ![Leg top view](docs/images/leg_top.png) | ![Coxa turned to −75°](docs/images/leg_coxa_-75.png) |

## Status

| Area | State |
| --- | --- |
| Leg design (Fusion 360) | Done: coxa, femur, curved hollow tibia, servo pockets with ventilation |
| Physics simulation (MuJoCo) | Running 24/7 on 4 computers (laptop, Raspberry Pi, 2 old laptops): trains gaits, stairs, climbing and self-righting |
| Body, electronics, firmware | Next |

## Design

- **Size:** about 2.7 kg, body 30 × 16 cm
- **Legs:** 3D-printed PETG, TPU feet. Coxa 60 mm, femur 157 mm, tibia 256 mm (axis to axis / foot tip)
- **Actuators:** 18× Feetech ST3215 12 V 30 kg·cm serial bus servos, one daisy-chain per leg. Position and load feedback lets each foot feel the ground and stop on contact.
- **Reflexes – ESP32-S3:** inverse kinematics, gaits (tripod, ripple for stairs, rearing up on 4 legs), balance from a BNO085 IMU, edge and step detection with 2× VL53L1X
- **Brain – Raspberry Pi 4:** LD19 360° lidar mapping, Camera Module 3 Wide object detection, local wake word, memory of rooms and learned tricks; an LLM is only used for conversation
- **Power:** 3S2P Li-ion (Molicel P42A), 40 A BMS, 30 A main fuse, one fuse per leg, anti-spark switch
- **Charging dock:** pogo-pin contacts under the belly, ideal diode, ESP32-C3 with display for charge current and battery state
- **Documentation:** formated by claude i did the documentation myself but claude made it not as ugly cuz i suck at documentations and stuff

## Why it needs all this hardware

Itsy is not a remote-controlled toy – it has to walk around a real house on its own, without a person watching, and climb real stairs. Every part has a job that nothing cheaper can do:

| Part | Why it is needed |
| --- | --- |
| **18× ST3215 bus servos** | A hexapod needs 3 joints per leg. With 2.7 kg and 25 cm tibias, cheap hobby servos (MG996R etc.) are far too weak and have no feedback. The ST3215 has 30 kg·cm, metal gears, a magnetic encoder and reports **position, load and temperature**. The load reading is how Itsy *feels* the floor: a foot stops when it touches a step instead of blindly driving to a position. The simulation showed average load of 31–35 % of holding torque – with weaker servos it can't lift its body up a 17.5 cm step. |
| **ESP32-S3 (reflexes)** | Balance and leg control have to run hard real-time at 125 Hz, which Linux on the Pi can't guarantee. If the Pi crashes or is busy, the ESP32 keeps Itsy standing and safe. |
| **Raspberry Pi 4 (brain)** | Lidar mapping, camera object detection, wake word and the memory of rooms run locally – too much for a microcontroller. Everything works offline; the internet is only needed for talking. |
| **BNO085 IMU** | Knows which way is up. Needed for balance on stairs and to notice when it's tipping, and to stand back up after a fall. |
| **2× VL53L1X ToF** | Measure the step in front and the edge below. Without them Itsy can't see how high a step is or that it is about to walk off the top of the stairs. |
| **LD19 360° lidar** | Builds a map of the house so Itsy knows where rooms, the stairs and its charging dock are, and can keep out of no-go rooms. A camera alone can't measure distances reliably in the dark. |
| **Camera Module 3 Wide** | Recognizes people, the cat and objects. Wide angle so it sees the floor and steps close to its feet too. |
| **ReSpeaker mic array** | Hears "Itsy" from across the room and knows which direction you're calling from, so it can turn and come to you. |
| **3S2P Molicel P42A** | 18 servos can pull over 20 A at peak when climbing. These cells handle 45 A each, so the voltage doesn't sag and the Pi doesn't brown out mid-climb. 3S matches the 12 V servos without extra converters. |
| **BMS, fuses, anti-spark switch** | Li-ion in a robot that roams the house unattended has to be safe: the BMS protects the cells, the main fuse and per-leg fuses stop a jammed servo or short from becoming a fire, the switch is the emergency stop. |
| **INA226 current sensors** | Itsy knows its real battery level and current draw, goes to charge in time and shuts the Pi down cleanly instead of corrupting the SD card. |
| **Charging dock (pogo pins, ideal diode, ESP32-C3)** | Without a dock a pet robot is dead after an hour. The dock lets it charge itself; the ideal diode keeps the battery from back-feeding the contacts, the display shows charge state. |
| **OLED eyes + speaker** | Its personality: it shows mood with its eyes and answers you. A pet you can't read isn't a pet. |
| **PETG + TPU** | PETG is tougher and more heat resistant than PLA (servos get warm); TPU feet grip on wood and tiles so it doesn't slip on the stairs. |

Before buying anything I tested the design in a physics simulation: leg lengths, servo load, battery current and gaits are all checked there first, so the money goes into parts that are proven to work.

### Joint ranges (from CAD)

| Joint | Range |
| --- | --- |
| Coxa | ±75° |
| Femur | 95° up, 50° down |
| Knee | +11° to −218° (229° total) |

These ranges were measured on a single leg **without the body**. With the body attached, some combinations would collide: fully folded as in the left picture, the tibia would stab into Itsy's own body. The firmware will therefore check every pose against a keep-out zone around the body, on top of the per-joint limits.

| Folded (knee −218°, measured without body) | Extended (knee +11°, femur 60° down, measured without body) |
| --- | --- |
| ![Leg folded](docs/images/leg_folded.png) | ![Leg extended](docs/images/leg_extended.png) |

## Simulation results

The leg proportions come from simulation: 1.4× longer legs were the best all-round choice, with average servo load at 31–35 % of holding torque. Results using only onboard sensors (ToF, camera, foot contact, IMU), with servo speed capped at the real ST3215 limit (~4.7 rad/s):

| Task | Best result |
| --- | --- |
| Sprint 6 m | 12.1 s (ripple gait, new legs; usually 13.5–15 s) |
| Obstacle course | 18.9 s (tripod gait, new legs, no falls) |
| Mixed stairs up to 17.5 cm | 25.5 s (old legs), ~50 s with new legs and real servo speed |
| Careful stair gait (new) | stairs up to 14 cm, every step planned, training towards 17.5 cm |
| Block climb | 28 cm, 40.3 s (old legs) |
| Self-righting | recovers from 45–75° tilt |

Training runs around the clock on my laptop, the Raspberry Pi and two old laptops that sync over GitHub every 10 minutes; the trainer only keeps a new best if it holds up over several runs, so it can't drift off with a lucky fluke.

![Leg length change](docs/images/leg_length_comparison.png)

## Repository

| Folder | Contents |
| --- | --- |
| `cad/` | STEP export of one complete leg (coxa, femur, tibia, 3 servos) |
| `docs/` | Bill of materials and images |

## Bill of materials

See [docs/bom.csv](docs/bom.csv). Total about $980 (Raspberry Pi 4, TPU filament and the 3D printer not included). (Kisses if you actually read this)

## License and sharing

Itsy (CAD, images, documentation and BOM) is © 2026 Kili07927 and licensed under [CC BY-SA 4.0](LICENSE). You may build, modify and share it, as long as you **credit Kili07927 with a link to this repository** and share your changes under the same license.

**If you build your own Itsy, please share what you learn too:** your own measurements, simulation data, gait settings, CAD changes and test results. Open an issue or a pull request here, or publish them in your own repo and link back. Random easteregg cuz nobody reads the fineprint.
