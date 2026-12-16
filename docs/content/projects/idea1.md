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
* **CAD Software:** Autodesk Fusion 360 (parametric 3D modeling and assembly)
* **Export Formats:** `.DXF` (for 2D laser-cut plywood and acrylic parts) and `.STL` (for 3D-printed mounts, probe housing, and silicone gasket mold)

### Process of Making It
1. **Electronic Component Clearance Modeling:** Created reference bounding boxes for the custom `ESP32-WROOM-32D` PCB (`55 × 45 mm`), `Tower Pro SG90` micro-servo (`23 × 12.5 × 22 mm`), and `HC-SR04` ultrasonic module (`45 × 20 × 15 mm`) to verify internal spacing and prevent wire collisions.
2. **Stacked Circular Lid Enclosure:** Sketched and extruded a `140 mm` diameter multi-layer housing composed of `4 mm` rings—including a top dial plate with a `6.5 mm` center servo bore and three `5 mm` LED holes, an internal mounting plate with cutouts for the servo and PCB standoffs, and a bottom moisture barrier plate.
3. **Underside Sensor Cradle & Forked Turbidity Probe:** Modeled a snap-fit cradle beneath the bottom plate to hold the `HC-SR04` transducers facing downward, alongside a U-shaped forked optical probe (`10 mm` water gap) featuring aligned `5.2 mm` pockets for the IR LED and photodiode with concealed internal wire channels.
4. **Non-Invasive Rim Clamps & Gasket Mold:** Designed two adjustable L-shaped side brackets with `M6` nut traps for thumbscrew tightening onto container rims, plus a two-part circular mold for casting a waterproof silicone ring seal.
5. **Fabrication File Preparation:** Projected the flat lid layers and dial pointer arrow into `.DXF` files for laser cutting, and exported the brackets, sensor cradle, forked probe, and gasket mold as `.STL` files for 3D printing.

---

## Circuit Design

![ESP32-WROOM-32D Schematic and PCB Layout](images/water-monitor-circuit.png)

### Pinout Mapping (`ESP32-WROOM-32D`)

| ESP32 Pin | Pin # | Signal Net | Connected Component | Notes / Conditioning |
| :--- | :---: | :--- | :--- | :--- |
| **`3V3`** | 2 | `+3.3V` | Regulated Logic Rail | Fed by `V-REG 3.3 150mA` with decoupling capacitor to `GND` |
| **`GND`** | 1, 15, 38 | `GND` | Common Ground | Tied to common ground copper pour |
| **`EN`** | 3 | `RESET` | Reset Tactile Button | `10 kΩ` pull-up to `+3.3V`; button pulls to `GND` |
| **`IO0`** | 25 | `BOOT_SW` | Boot/Flash Tactile Button | `10 kΩ` pull-up to `+3.3V`; button pulls to `GND` for programming |
| **`TXD0` (`IO1`)** | 35 | `UART_TX` | FTDI `1x6` Header | Connects to programmer `RX` |
| **`RXD0` (`IO3`)** | 34 | `UART_RX` | FTDI `1x6` Header | Connects to programmer `TX` |
| **`IO34` (`ADC1`)** | 6 | `TURBIDITY_IN` | IR Photodiode Receiver | Emitter to `IO34` with `10 kΩ` pull-down to `GND` |
| **`IO25`** | 10 | `US_TRIG` | HC-SR04 `TRIG` | Direct `3.3V` trigger signal |
| **`IO26`** | 11 | `US_ECHO` | HC-SR04 `ECHO` | `4.99 kΩ` / `10 kΩ` voltage divider (`5V` → `3.33V`) |
| **`IO27`** | 12 | `SERVO_PWM` | SG90 Micro-Servo Signal | PWM output driving the dial pointer |
| **`IO14`** | 13 | `LED_GREEN` | Green Status LED | Through `499 Ω` current-limiting resistor (`FULL / CLEAN`) |
| **`IO32`** | 8 | `LED_BLUE` | Blue Status LED | Through `499 Ω` current-limiting resistor (`REFILL`) |
| **`IO33`** | 9 | `LED_RED` | Red Status LED | Through `499 Ω` current-limiting resistor (`CLEAN FILTER`) |
| **`IO13`** | 16 | `CAL_BTN` | Calibration Button | Pulls to `GND` (`INPUT_PULLUP`) to set baseline thresholds |

### Required Components & Functions

| Component (DGI Lab Inventory) | Qty | Function in Circuit |
| :--- | :---: | :--- |
| **`ESP32 WROOM 32D`** | 1 | Main 3.3V microcontroller reading sensors and controlling outputs |
| **`V-Reg 5V 1A`** & **`V-REG 3.3 150mA`** | 1 each | Regulates incoming power to `+5V` (servo/ultrasonic) and `+3.3V` (ESP32/IR probe) |
| **`canakit adaptor 5v(2.5A)`** | 1 | External `5V` DC power supply for the monitor |
| **`Ultrasonic Sensor` (HC-SR04)** | 1 | Non-contact distance sensor measuring remaining water height in the tank |
| **`IR LED Photo Diode`** (Pair) | 1 | Optical emitter and receiver inside the forked probe to measure water turbidity |
| **`Micro Servo motor`** (SG90) | 1 | Rotates the physical wooden dial pointer across the top gauge scale |
| **`LED GREEN`** & **`Random LED`** (Blue, Red) | 3 | Provides across-the-room color status indication (`Full`, `Refill`, `Clean Filter`) |
| **`Tactile SPST`** | 3 | Push buttons for `EN` (Reset), `IO0` (Boot/Flash), and sensor calibration |
| **SMD Resistors** (`100 Ω`, `499 Ω`, `4.99 kΩ`, `10 kΩ`) | 1 set | Current limiting for LEDs, pull-ups/pull-downs, and `ECHO` voltage divider |
| **`1000Pf CAP`** | 2 | Power rail decoupling capacitors near the voltage regulator and ESP32 |
| **`TH MALE HEADER`** | 1 strip | Modular breakaway headers for FTDI programming, servo, and external sensors |