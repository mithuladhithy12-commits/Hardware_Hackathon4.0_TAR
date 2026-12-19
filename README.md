# TrolleyBot: autonomous trolley mover

**Team 57, TheHackStreetBoys** · PCB Cupid Hardware Hackathon 4.0 · Coimbatore, 16–19 December 2026
**Track:** Factory Floor Intelligence

TrolleyBot is a low-profile robot that finds a factory trolley with its camera, drives underneath it and stops in position, so trolleys can be moved around the shop floor without a person pushing them.

![TrolleyBot](media/photos/01_robot_hero.jpg)
<!-- TODO: replace with your best photo of the finished robot -->

**Demo video (1–2 min):** [Watch on YouTube](ADD_VIDEO_LINK)

---

## Contents

1. [Problem statement](#problem-statement)
2. [Target users](#target-users)
3. [How it works](#how-it-works)
4. [Hardware](#hardware)
5. [Bill of materials](#bill-of-materials)
6. [Wiring](#wiring)
7. [PCB](#pcb)
8. [3D / CAD](#3d--cad)
9. [Firmware](#firmware)
10. [FirmGen (CraftifAI)](#firmgen-craftifai)
11. [Build instructions](#build-instructions)
12. [Current limitations](#current-limitations)
13. [Photos](#photos)
14. [Repository layout](#repository-layout)
15. [Team](#team)

---

## Problem statement

In small and mid-sized factories, parts and work-in-progress move between machines on wheeled metal trolleys. Today a worker pushes each trolley by hand. That ties up skilled people with low-value work, slows the line when no one is free, and causes strain injuries from pushing heavy loads.

Off-the-shelf AGVs and AMRs that tow or lift trolleys cost lakhs of rupees and usually need the floor, the trolleys or the layout changed. Most small factories can't justify that.

We spoke with industry experts in Coimbatore to understand how trolleys are moved today and what a low-cost alternative would need to do.

**Our goal:** a cheap, small robot that works with the trolleys a factory already has. It slides underneath, so it needs no changes to the trolley and takes no extra floor space.

## Target users

- **Small and mid-sized manufacturers** (machine shops, foundries, textile and pump units) that move parts between stations on trolleys
- **Production supervisors** who want material to keep flowing between machines without pulling operators off their work
- **Warehouse and stores teams** moving bins and kits on wheeled platforms

## How it works

1. **Search:** the camera, on a pan servo, scans for a trolley.
2. **Detect:** an Edge Impulse object-detection model running on the ESP32-S3 recognizes the trolley in the camera image.
3. **Approach:** the robot turns toward the trolley and drives forward, keeping it centered in the frame.
4. **Drive under:** at about 65 mm tall, the robot fits under a trolley with at least 70 mm of clearance.
5. **Stop:** the robot stops in position under the trolley.

The robot is fully autonomous. No phone or remote control is needed.

<!-- TODO: add a simple diagram or GIF of the search → detect → approach → drive-under sequence -->

## Hardware

| Part | Role |
|---|---|
| ESP32-S3 board (PCB Cupid Glyph ESP32-S3) | Main controller; runs the detection model and drives the motors |
| Camera module | Trolley detection |
| MG90S servo | Pans the camera (limited to ±60°) |
| TB6612FNG dual motor driver | Drives the two wheel motors |
| 2 × BO gear motors with 65 mm rubber wheels | Differential drive |
| 3D-printed caster and rear skid | Front support and anti-tip |
| 18650 Li-ion cells in parallel | Power, 3.0–4.2 V |
| WS2812B LEDs | Status lights |
| Custom carrier PCB | Connects everything; power protection |

<!-- TODO: confirm the exact camera module and ESP32-S3 board used in the final build -->

## Bill of materials

All parts came from the PCB Cupid event shop, out of the ₹5,000 team budget.

| # | Item | Qty | Unit (₹) | Total (₹) |
|---|---|---|---|---|
| 1 | Glyph ESP32-S3 development board (no headers) | 1 | 899 | 899 |
| 2 | ESP32S-CAM with camera module | 1 | 999 | 999 |
| 3 | TB6612FNG dual motor driver (no headers) | 1 | 199 | 199 |
| 4 | BO motor (single shaft) | 2 | 129 | 258 |
| 5 | BO motor wheel | 2 | 129 | 258 |
| 6 | MG90S metal-gear micro servo | 2 | 299 | 598 |
| 7 | 18650 Li-ion cell | 3 | 149 | 447 |
| 8 | Single-cell battery holder | 3 | 99 | 297 |
| 9 | WS2812B LED, pack of 5 | 1 | 49 | 49 |
| 10 | Female-to-female jumper wires, pack of 20 | 1 | 59 | 59 |
| | Event delivery | | | 99 |
| | **Total** | | | **₹4,162** |

3D-printed parts (PLA) and the laser-cut test trolley are not included in this total.

<!-- TODO: remove any line that is not in the final robot, and add parts bought later -->

## Wiring

**Power:** 18650 cells in parallel → fuse → switch → reverse-polarity MOSFET → board. Red wires are battery positive and black wires are ground only.

| Function | ESP32-S3 pin |
|---|---|
| Motor A: PWMA / AIN1 / AIN2 | IO13 / IO14 / IO15 |
| Motor B: PWMB / BIN1 / BIN2 | IO16 / IO17 / IO18 |
| TB6612 STBY | 3V3 (always enabled) |
| Camera pan servo signal | IO1 |
| Battery sense (100k/100k divider) | IO6 |
| WS2812B data | IO35 |
| I2C (Qwiic) SDA / SCL | IO4 / IO5 |

Servo cables: brown = GND, red = V+, yellow = signal.

Full wiring diagram: [`docs/wiring_diagram.png`](docs/wiring_diagram.png)

<!-- TODO: check this table against the final firmware pin definitions -->

## PCB

A 2-layer carrier board connects the ESP32-S3, motor driver, battery, servo, camera and sensors, with on-board power protection.

| Item | Details |
|---|---|
| Tool | KiCad |
| Size | 80 × 60 mm, 2 layers, 1.6 mm FR4 |
| Protection | 3 A PTC fuse, power switch, P-MOSFET reverse polarity, SMBJ5.0A TVS, bulk capacitors |
| Design rules | 0.25 mm min track, 0.254 mm min spacing, 0.356 mm min drill, 0.71 mm via; 1.5 mm power tracks |
| Antenna | Copper keepout under the ESP32-S3 antenna |
| Mounting | 4 × M3 holes |

- **KiCad source:** [`pcb/kicad/`](pcb/kicad/)
- **Gerbers:** [`pcb/gerbers/`](pcb/gerbers/) · zipped for fab: [`pcb/TrolleyCarrier-gerbers.zip`](pcb/TrolleyCarrier-gerbers.zip)
- **CircuitSpell public project:** [Open in CircuitSpell](ADD_CIRCUITSPELL_PUBLIC_LINK)

![PCB top view](pcb/images/preview_top.png)

## 3D / CAD

The chassis and camera mount were designed for printing on a Bambu Lab A1 (PLA, 0.28 mm layers).

| File | Description |
|---|---|
| [`cad/chassis.step`](cad/chassis.step) | Main chassis plate with motor pockets |
| [`cad/camera_holder.step`](cad/camera_holder.step) | Camera mount on the pan servo, tilted 20° up |
| [`cad/caster.step`](cad/caster.step) | Front caster wheel assembly |
| [`cad/rear_skid.step`](cad/rear_skid.step) | Rear anti-tip skid |
| [`cad/full_model.stl`](cad/full_model.stl) | Complete robot model |

<!-- TODO: export STEP files from your CAD tool and match these file names -->

**Key dimensions**

- Overall height about 65 mm (set by the drive wheels); chassis rim about 43 mm
- Width about 217 mm including wheels
- Needs at least 70 mm of clearance under the trolley

**Test trolley:** a laser-cut 510 × 390 mm platform on four 60 mm wheels, with the platform underside 80 mm off the floor and 302 mm clear between the wheel forks. DXF files are in [`cad/test_trolley/`](cad/test_trolley/).

## Firmware

Source: [`firmware/`](firmware/)

- **MCU:** ESP32-S3
- **Detection:** Edge Impulse object-detection model, trained on trolley images and deployed as a library on the ESP32-S3
- **Motor control:** PWM at 20 kHz through the TB6612FNG, with speed ramping so the robot doesn't jerk
- **Camera pan:** MG90S at 50 Hz, hard-limited to ±60°
- **Status LEDs:** WS2812B shows the robot's state
- **Logging:** USB serial at 115200 baud

<!-- TODO: describe the main loop / state machine in 3–5 lines, and link the Edge Impulse project if it is public -->

## FirmGen (CraftifAI)

We used FirmGen to generate and iterate on the firmware.

- **Exported FirmGen chat:** [`firmgen/firmgen_chat_export`](firmgen/)
- **Task plan and iteration history:**

![FirmGen generated plan](firmgen/screenshots/01_plan.png)
![FirmGen iteration history](firmgen/screenshots/02_iterations.png)

<!-- TODO: add the screenshots and the exported chat file to firmgen/ -->

## Build instructions

1. **Print the parts:** print the chassis, camera holder, caster and rear skid in PLA (0.28 mm, 2 walls, 0–10% infill, no supports).
2. **Fit the motors:** mount the BO motors flat against the pocket walls (the shafts are short) and press on the wheels. Drill the shaft holes to about 6.5 mm if they're tight.
3. **Fit the camera:** stand the MG90S upright in the front pocket (M2 screws), screw the camera holder to the servo horn, and attach the camera with foam tape.
4. **Assemble the electronics:** solder headers to the ESP32-S3 and TB6612, fit them to the carrier PCB, and connect the motors, servo and camera.
5. **Prepare the battery:** charge all cells to the same voltage (within 0.1 V) before joining them in parallel. Check polarity with a multimeter before connecting.
6. **Flash the firmware:** open [`firmware/`](firmware/) in Arduino IDE / ESP-IDF, choose the ESP32-S3 board, and upload over USB-C.
7. **Test:** with the wheels off the ground, run the motor test, then place the robot in front of a trolley and power it on.

## Current limitations

- **No latch yet.** The robot drives under the trolley and stops, but doesn't yet lock onto it to pull it. A lifting or latching mechanism is the next step.
- **Trolley clearance:** the trolley needs at least 70 mm underneath. Smaller wheels would lower the robot.
- **Low-voltage servo:** the servo runs from the 3.7 V pack, below its rated 4.8–6 V, so it has less torque. A 5 V boost converter would fix this.
- **Detection range:** the model was trained on a limited set of trolley images and lighting conditions. More factory-floor data would make it more reliable.
- **Navigation:** there is no map or path planning yet. The robot reacts to what the camera sees.
- **PCB revision:** the 80 × 60 mm rev 1.0 Gerbers need their ground pour clearances fixed and the remaining nets routed before fabrication.

## Photos

| | |
|---|---|
| ![Robot](media/photos/01_robot_hero.jpg) | ![Electronics](media/photos/02_electronics.jpg) |
| ![Under the trolley](media/photos/03_under_trolley.jpg) | ![Build in progress](media/photos/04_build_progress.jpg) |
| ![PCB](media/photos/05_pcb.jpg) | ![Team](media/photos/06_team.jpg) |

<!-- TODO: add 4–6 photos with these names, including a group photo -->

## Repository layout

```
Hardware_Hackathon4.0_TrolleyBot/
├── README.md
├── pcb/
│   ├── kicad/                      KiCad project (.kicad_pro, .kicad_sch, .kicad_pcb)
│   ├── gerbers/                    Gerber + drill files
│   ├── TrolleyCarrier-gerbers.zip  Gerbers zipped for fab upload
│   └── images/                     PCB renders
├── firmware/                       Source code
├── firmgen/                        Exported FirmGen chat + screenshots
├── cad/                            STEP / STL files and test trolley DXFs
├── docs/                           Wiring diagram and notes
└── media/
    └── photos/                     Project and team photos
```

## Team

| Name | Role |
|---|---|
| Saatvik | Hardware, PCB design, 3D printing |
| Ishaan | AI, software and pitching |
| Mithul | Build and assembly |
| Devnath | Mechanical design and troubleshooting |

Built at PCB Cupid Hardware Hackathon 4.0. Thanks to PCB Cupid, CraftifAI (FirmGen) and the mentors.
