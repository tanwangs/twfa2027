---
title: "Dormitory Water Filter & Tank Monitor"
---
# Dormitory Water Filter & Tank Monitor

## Introduction
The Dormitory Water Filter & Tank Monitor is a non-invasive, clamp-on smart lid designed for shared student drinking-water dispensers at The Royal Academy.
Using an `ESP32-WROOM-32D`, an ultrasonic sensor, and a DIY optical turbidity probe, it displays real time water levels and filter health on a physical servo driven dial.

![Concept Sketch of the Dormitory Water Filter and Tank Monitor](images/water-monitor-sketch.png)

## Why I Selected It
1. It solves a practical daily boarding-campus issue by preventing empty dispensers and alerting students before degraded filters affect water quality.
2. It aligns directly with the Bhutan Baccalaureate's *Physical* and *Social Areas of Development* by supporting student health and sustainable campus resource management.
3. Every required component is stocked in the DGI Fab Lab inventory and integrates cleanly across laser cutting, 3D printing, molding and casting, and PCB milling.

---

## 3D Design

### What It Was Made Using
* **3D Modeling Software:** Blender (configured in millimeter precision units for CAD-accurate assembly)
* **Export Formats:** `.STL` (for 3D-printed mounts, probe housing, and silicone gasket mold) and `.SVG` / `.DXF` (for 2D laser-cut plywood and acrylic layers)

### Process of Making It
1. **Electronic Component Clearance Modeling:** Set Blender's scene units to millimeters (`mm`) and created reference meshes for the custom `ESP32-WROOM-32D` PCB (`55 × 45 mm`), `Tower Pro SG90` micro-servo (`23 × 12.5 × 22 mm`), and `HC-SR04` ultrasonic module (`45 × 20 × 15 mm`) to verify internal fit and wire routing.
2. **Stacked Circular Lid Enclosure:** Modeled a `140 mm` diameter multi-layer housing composed of `4 mm` rings—using Boolean difference modifiers to cut a `6.5 mm` center servo bore and three `5 mm` LED holes in the top dial plate, alongside cutouts in the internal mounting plate for the servo and PCB standoffs.
3. **Underside Sensor Cradle & Forked Turbidity Probe:** Sculpted and extruded a snap-fit cradle beneath the bottom moisture barrier plate to hold the `HC-SR04` transducers facing downward, plus a U-shaped forked optical probe (`10 mm` water gap) with aligned `5.2 mm` pockets for the IR LED and photodiode and hollow internal wire channels.
4. **Non-Invasive Rim Clamps & Gasket Mold:** Built two adjustable L-shaped side brackets with hexagonal nut traps for thumbscrew tightening onto container rims, along with a two-part circular mold for casting a waterproof silicone ring seal.
5. **Fabrication File Export:** Exported the 3D-printed brackets, sensor cradle, forked probe, and gasket mold as watertight `.STL` meshes, and exported the flat 2D profiles of the lid layers and dial pointer arrow for laser cutting.

---

## Circuit Design

### Simulation & PCB Tools
* **Circuit Simulation:** Wokwi (used to simulate the `ESP32`, `Ultrasonic Distance Sensor (HC-SR04)`, analog turbidity input, `Servo` dial sweep, and `LED` indicators before hardware assembly)
* **PCB Design:** KiCad (used for schematic capture and single-sided `FR-1` board routing for the Roland SRM-20)

![Wokwi Simulation and ESP32-WROOM-32D Circuit Design](images/water-monitor-circuit.png)

### Pinout Mapping (`ESP32-WROOM-32D`)

| ESP32 Pin | Pin # | Signal Net | Connected Component (Wokwi) |
| :--- | :---: | :--- | :--- |
| **`3V3`** | 2 | `+3.3V` | `3V3` Power Rail |
| **`GND`** | 1, 15, 38 | `GND` | `GND` Ground Rail |
| **`EN`** | 3 | `RESET` | `Pushbutton` (Reset) |
| **`IO0`** | 25 | `BOOT_SW` | `Pushbutton` (Boot/Flash) |
| **`TXD0` (`IO1`)** | 35 | `UART_TX` | Serial Monitor / UART TX |
| **`RXD0` (`IO3`)** | 34 | `UART_RX` | Serial Monitor / UART RX |
| **`IO34` (`ADC1`)** | 6 | `TURBIDITY_IN` | `Potentiometer` / `Photoresistor (LDR) Sensor` |
| **`IO25`** | 10 | `US_TRIG` | `Ultrasonic Distance Sensor (HC-SR04)` (`TRIG`) |
| **`IO26`** | 11 | `US_ECHO` | `Ultrasonic Distance Sensor (HC-SR04)` (`ECHO`) |
| **`IO27`** | 12 | `SERVO_PWM` | `Servo` (`PWM`) |
| **`IO14`** | 13 | `LED_GREEN` | `LED` (Green) |
| **`IO32`** | 8 | `LED_BLUE` | `LED` (Blue) |
| **`IO33`** | 9 | `LED_RED` | `LED` (Red) |
| **`IO13`** | 16 | `CAL_BTN` | `Pushbutton` (Calibration) |

### Required Components & Functions

| Component (Wokwi Term) | Wokwi Element ID | Qty | Function in Circuit |
| :--- | :--- | :---: | :--- |
| **`ESP32`** | `wokwi-esp32-devkit-v1` | 1 | Main 3.3V microcontroller reading sensor inputs and driving the dial and status LEDs |
| **`Ultrasonic Distance Sensor (HC-SR04)`** | `wokwi-hc-sr04` | 1 | Non-contact ultrasonic sensor measuring remaining water level in the tank |
| **`Potentiometer`** *(or **`Photoresistor (LDR) Sensor`**)* | `wokwi-potentiometer` / `wokwi-photoresistor-sensor` | 1 | Simulates the analog voltage output of the DIY IR LED and photodiode turbidity probe |
| **`Servo`** | `wokwi-servo` | 1 | Actuates the physical wooden dial pointer across the `Full`, `Refill`, and `Clean Filter` gauge scale |
| **`LED`** (Green, Blue, Red) | `wokwi-led` | 3 | Provides across-the-room color status indication (`Full`, `Refill`, `Clean Filter`) |
| **`Pushbutton`** | `wokwi-pushbutton` | 3 | Tactile switches for `EN` (Reset), `IO0` (Boot/Flash), and baseline sensor calibration |
| **`Resistor`** (`100 Ω`, `499 Ω`, `4.99 kΩ`, `10 kΩ`) | `wokwi-resistor` | 1 set | Current limiting for the LEDs, pull-up/pull-down networks, and `ECHO` 5V-to-3.3V voltage divider |
| **`VCC` (`5V` / `3V3`) & `GND`** | Power Rails | 1 set | Simulates the external `5V` DC supply (servo/ultrasonic) and regulated `3.3V` logic rail |