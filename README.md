# Itsy – a stair-climbing pet spider robot

![Itsy – simulation](docs/images/itsy_sim_title.png)

Itsy is a 6-legged, 18-servo hexapod that roams the house like a pet: it maps the rooms with lidar, recognizes people and our cat, answers when you say "Itsy", climbs real stairs and drives itself to its charging dock when the battery runs low.

**Contents:** [How it works](#how-it-works) · [Stair-climbing logic](#stair-climbing-logic) · [Status](#status) · [Design](#design) · [Why it needs all this hardware](#why-it-needs-all-this-hardware) · [Simulation results](#simulation-results) · [Bill of materials](#bill-of-materials)

![Itsy running the obstacle course in the MuJoCo simulation (real time)](docs/images/itsy_parcours.gif)

*Current state after just 1 day of training in the simulation – still far from perfect, it will keep learning. It isnt learning everything from scratch but building up from my code.*

![Itsy running the obstacle course on day 2 of training (real time)](docs/images/itsy_parcours_day2.gif)

*Day 2: new legs (v2) and the real servo speed limit of the ST3215 (~4.7 rad/s) in the simulation. Best obstacle course time went from 34–38 s down to 18.9 s, without falling once.*

### Stairs: old vs. new gait

| Old: fast ripple gait (code of 25.11., real time) | New: careful step-by-step gait (3× speed) |
| --- | --- |
| ![Old stair gait](docs/images/itsy_stairs_old.gif) | ![New stair gait](docs/images/itsy_stairs_new.gif) |

*Left: the old gait gets up mixed stairs up to 17.5 cm (up and down) in about 50 s, but it wobbles a lot and bangs its body and legs into the steps. Right: my new stair gait, rebuilt from scratch: one leg at a time, it plans every move on its own model of the stairs, only touches with the foot tips and always keeps the center of mass over the other feet. It is much slower on purpose – on a real robot falling down the stairs is not an option. How it works is explained [below](#stair-climbing-logic).*

### New stair gait on different step heights

| 10 cm steps | 17.5 cm steps, try 1 | 17.5 cm steps, try 2 |
| --- | --- | --- |
| ![New stair gait on 10 cm steps](docs/images/itsy_stairs_new_10cm.gif) | ![New stair gait on 17.5 cm steps, try 1](docs/images/itsy_stairs_new_17.5cm_try1.gif) | ![New stair gait on 17.5 cm steps, try 2](docs/images/itsy_stairs_new_17.5cm_try2.gif) |

*17.5 cm is the height of real house stairs and the goal of the stair training.*

## How it works

Itsy has two "brains" with clearly split jobs, so a slow or crashed Linux computer can never make it fall over.

```mermaid
flowchart LR
    subgraph PI["Raspberry Pi 4 – brain (slow, smart)"]
        LIDAR["LD19 lidar<br/>map of the house"]
        CAM["Camera Module 3<br/>people, cat, objects"]
        MIC["ReSpeaker<br/>wake word + direction"]
        PLAN["Behaviour + memory<br/>where to go, what to do"]
        LIDAR --> PLAN
        CAM --> PLAN
        MIC --> PLAN
    end
    subgraph ESP["ESP32-S3 – reflexes (fast, 125 Hz)"]
        GAIT["Gait engine<br/>tripod / ripple / stair gait"]
        IK["Inverse kinematics<br/>foot target → 3 joint angles"]
        BAL["Balance<br/>IMU + foot load"]
        GAIT --> IK
        BAL --> IK
    end
    PLAN -- "UART: walk to x,y / climb / dock" --> GAIT
    ESP -- "state, battery, falls" --> PLAN
    IK -- "half-duplex servo bus,<br/>6 chains × 3 servos" --> SERVO["18× ST3215<br/>position + load + temp"]
    SERVO -- "angle + load = foot feels the ground" --> BAL
    IMU["BNO085 IMU"] --> BAL
    TOF["2× VL53L1X ToF<br/>step ahead, edge below"] --> GAIT
```

1. **The Pi decides *what* to do.** It builds a lidar map of the house, recognizes people and the cat with the camera, listens for "Itsy" and remembers rooms and tricks. It only sends high-level commands to the ESP32: *walk to this point*, *climb the stairs*, *go to the dock*. Everything runs offline; an LLM is only used for talking.
2. **The ESP32 decides *how* to move.** Every 8 ms it reads all 18 servos (angle + load) and the IMU, runs the gait, turns each foot target into three joint angles (inverse kinematics) and sends them over the servo bus. If the Pi stops answering, the ESP32 keeps Itsy standing safely.
3. **The feet feel the ground.** The ST3215 servos report their load. When a swinging foot's load rises, the foot has touched something, so it stops right there instead of driving on to a fixed angle. That is what lets Itsy stand on uneven floors and on steps it has never measured.
4. **Same code in simulation and on the robot.** The kinematics are shared between the MuJoCo simulation and the ESP32 firmware, so what the trainer learns in simulation (gait parameters, leg proportions) carries over to the real robot.

### Power and charging

```mermaid
flowchart LR
    BAT["3S2P Molicel P42A<br/>12.6 V, 8.4 Ah"] --> BMS["BMS 40 A"] --> F30["30 A main fuse"] --> SW["Anti-spark switch<br/>(emergency stop)"]
    SW --> CAP["2200 µF buffer"] --> FB["Fuse block"]
    FB -- "7.5 A per leg" --> LEGS["6 servo chains"]
    FB -- "3 A" --> B1["5.1 V buck (EN)"] --> PI4["Raspberry Pi 4"]
    FB -- "3 A" --> B2["5 V buck"] --> ESP32["ESP32-S3 + sensors"]
    DOCK["Dock: 12.6 V charger<br/>pogo pins"] -- "belly contacts" --> ID["Ideal diode"] --> BMS
    INA["INA226"] -. "battery level" .-> ESP32
```

The ESP32 has its own supply and can switch the Pi off through the EN pin of its converter, so it can always shut the Pi down cleanly when the battery gets low. When the INA226 reports a low battery, the Pi plans a route to the dock on its map, and Itsy walks onto the pogo pins under its belly. The ideal diode lets current only flow *into* Itsy, so the belly contacts are never live.

## Stair-climbing logic

Stairs are the hardest thing Itsy does and the main design goal: getting up a normal house staircase (17.5 cm steps) on its own, without ever falling. Speed does not count at all – a robot that is up in 5 s but falls back down 1 time in 20 is useless.

The stair gait only uses what the real robot will have: **servo angles, IMU, load at the foot tips and the forward ToF sensor**. Its position comes from leg odometry (where the loaded feet are, outliers removed), not from the simulator.

### The order of the legs

Only one leg moves at a time; the other five always hold the body.

```mermaid
flowchart TD
    A([Start at the bottom]) --> S{"ToF: is there<br/>a step ahead?"}
    S -- no --> TOP([Up – stand and wait])
    S -- "yes: add it to my<br/>stair model" --> F["Front legs up, one after the other.<br/>The first one MEASURES the step height by feel"]
    F --> CHK{"Both front feet<br/>agree within 1.5 cm?"}
    CHK -- no --> RE["Feel again,<br/>take the median"] --> M
    CHK -- yes --> M["Middle feet move up to the edge,<br/>then step up"]
    M --> B["Body forward and parallel to the stairs,<br/>as far as it is still safe"]
    B --> R["Rear feet close to the edge,<br/>then step up"]
    R --> S
```

(Everything you see and read here from my robot training and stuff is still very early and there can and will be lots of changes)
(And i use old laptops and a rasperry pi for the simulations so it will take its time)

### One step of one leg

Every single leg move is planned on Itsy's **own model of the stairs** (edge positions from the ToF, heights it has felt with its feet) before anything moves:

```mermaid
flowchart TD
    G["Candidate foot positions on the next step:<br/>a grid between the edge and the next riser"] --> P["Planner searches body pose (height, pitch, yaw, x)<br/>+ foot target together"]
    P --> OK{"Check on the stair model:<br/>• foot reachable<br/>• centre of mass inside the other feet, with margin<br/>• nothing but foot tips touches anything (1 cm margin)"}
    OK -- "no plan" --> MR["Make room: the foot that is most in the way<br/>moves forward on its own step, then retry"] --> P
    OK -- "best plan" --> BODY["Shift the body to the planned pose first"]
    BODY --> LIFT["Lift: first BACK from the edge and UP,<br/>only then forward"]
    LIFT --> BUMP{"Tip bumps into<br/>the riser?"}
    BUMP -- yes --> HIGH["Back off 3 cm, go 2 cm higher,<br/>try again (max 3×)"] --> LIFT
    BUMP -- no --> DOWN["Lower slowly until the foot load says 'ground'"]
    DOWN --> LEARN["Store where the foot really is<br/>and how high the step really was"]
```

In short, as pseudocode:

```python
while stairs_ahead():                      # forward ToF sees another riser
    add_step_to_model(height=median_of_heights_felt_so_far)
    for leg in front_legs:  step_up(leg, measure=True)   # first foot feels the real height
    move_middle_and_rear_feet_to_edge()
    for leg in middle_legs: step_up(leg)
    body_forward_while_safe()
    for leg in rear_legs:   step_up(leg)

def step_up(leg):
    plan = search(body_pose, foot_target)   # reach + centre of mass + only-foot-tips-touch, on own model
    if not plan: make_room(); retry()
    move_body(plan.pose)
    lift_back_and_up(leg); swing_forward(leg)
    if tip_bumped: back_off(); go_higher(); retry()   # max 3 times
    lower_until_load(leg)                  # servo load = foot is on the step
    remember_real_foot_position(leg)
```

**Safety details that make it calm:**

- **Slip detection:** if a standing foot drifts more than 2.2 cm from where leg odometry expects it, Itsy notices, updates where that foot is, lowers its body and looks again before the next move.
- **Height memory:** each new step is first assumed to be as high as the median of the steps so far; the first front foot then corrects it by feel.
- **Smooth everything:** body and feet move along smoothed paths with speed limits (start values: swing 16 cm/s, touch-down 5 cm/s, body 7 cm/s), and the servo commands are rate-limited.
- **Tilt and position correction:** a slow integral controller keeps the body at the planned height and pitch using the IMU, so it doesn't sag when servos warm up.

### How it learns the stairs

37 numbers decide the gait: how far from the edge the feet go, how high they swing, safety margins, body height and pitch, how often the rear feet step closer, and so on. A trainer tunes them in simulation, starting at 8 cm steps and raising the height in 2 cm steps up to 17.5 cm:

- The Raspberry Pi and one laptop core try **big** changes, the other cores fine-tune the current best.
- A challenger only wins if it climbs **at least as many stairs, falls no more often, is clearly better on the same stairs, and confirms it on new, random stairs.** Speed never counts.
- The devices sync over GitHub every 10 minutes and test each other's champion like any other challenger.

Training has now reached the 17.5 cm level (real house stairs) on the laptop.

## Status

| Area | State |
| --- | --- |
| Leg design (Fusion 360) | Done: coxa, femur, curved hollow tibia, servo pockets with ventilation |
| Physics simulation (MuJoCo) | Running 24/7 on 4 computers (laptop, Raspberry Pi, 2 old laptops): trains gaits, stairs, climbing and self-righting |
| Body, electronics, firmware | Next |

## Design

![Itsy leg, isometric view](docs/images/leg_iso.png)

![Itsy leg render with dimensions: coxa 60 mm, femur 157 mm, tibia 256 mm](docs/images/leg_render_dimensions.png)

| Side | Top | Top, coxa at −75° |
| --- | --- | --- |
| ![Leg side view](docs/images/leg_side.png) | ![Leg top view](docs/images/leg_top.png) | ![Coxa turned to −75°](docs/images/leg_coxa_-75.png) |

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
| Careful stair gait (new) | every step planned, training has reached 17.5 cm steps |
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

Full list with shop links, quantities and prices: **[docs/bom.md](docs/bom.md)** (also as [docs/bom.csv](docs/bom.csv)).

| Category | CHF | USD |
| --- | ---: | ---: |
| Actuators (19× ST3215, bus adapter, cables) | 315 | 387 |
| Electronics (ESP32-S3, microSD, INA226, OLED eyes, protoboard) | 39 | 48 |
| Sensors (BNO085, 2× VL53L1X, LD19 lidar, camera, mic array, speaker) | 208 | 256 |
| Power (6× P42A, BMS, fuses, switch, buck converters, wiring) | 135 | 166 |
| Charging dock (charger, pogo pins, ideal diode, ESP32-C3, OLED) | 38 | 47 |
| Mechanics (PETG, bearings, screws + inserts) | 60 | 74 |
| **Total** | **795** | **≈ 978** |

Prices from Nov 2026 at about 1.23 USD per CHF. Not included because I already have them: Raspberry Pi 4, Pi cooler, TPU filament (CHF 20) and the 3D printer. (Kisses if you actually read this)

## License and sharing

Itsy (CAD, images, documentation and BOM) is © 2026 Kili07927 and licensed under [CC BY-SA 4.0](LICENSE). You may build, modify and share it, as long as you **credit Kili07927 with a link to this repository** and share your changes under the same license.

**If you build your own Itsy, please share what you learn too:** your own measurements, simulation data, gait settings, CAD changes and test results. Open an issue or a pull request here, or publish them in your own repo and link back. Random easteregg cuz nobody reads the fineprint.
