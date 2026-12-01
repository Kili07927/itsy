# Itsy – a stair-climbing pet spider robot

Itsy is a 6-legged, 18-servo hexapod that roams the house like a pet: it maps the rooms with lidar, recognizes people and our cat, answers when you say "Itsy", climbs real stairs and drives itself to its charging dock when the battery runs low.

![Itsy running the obstacle course in the MuJoCo simulation (real time)](docs/images/itsy_parcours.gif)

*Current state after just 1 day of training in the simulation – still far from perfect, it will keep learning. It isnt learning everything from scratch but building up from my code.*

![Itsy running the obstacle course on day 2 of training (real time)](docs/images/itsy_parcours_day2.gif)

*Day 2: new legs (v2) and the real servo speed limit of the ST3215 (~4.7 rad/s) in the simulation. Best obstacle course time went from 34–38 s down to 18.9 s, without falling once.*

![Itsy leg render with dimensions: coxa 60 mm, femur 157 mm, tibia 256 mm](docs/images/leg_render_dimensions.png)

| Side | Top | Top, coxa at −75° |
| --- | --- | --- |
| ![Leg side view](docs/images/leg_side.png) | ![Leg top view](docs/images/leg_top.png) | ![Coxa turned to −75°](docs/images/leg_coxa_-75.png) |

## Status

| Area | State |
| --- | --- |
| Leg design (Fusion 360) | Done: coxa, femur, curved hollow tibia, servo pockets with ventilation |
| Physics simulation (MuJoCo) | Running: trains gaits, stairs, climbing and self-righting |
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
| Mixed stairs up to 17.5 cm | 25.5 s (old legs) |
| Block climb | 28 cm, 40.3 s (old legs) |
| Self-righting | recovers from 45–75° tilt |

Training runs around the clock on the Raspberry Pi and my laptop; the trainer only keeps a new best if it holds up over several runs, so it can't drift off with a lucky fluke.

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
