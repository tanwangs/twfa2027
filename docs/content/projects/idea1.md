---
title: "Dormitory Water Filter & Tank Monitor"
---
# Dormitory Water Filter & Tank Monitor

## Introduction
The Dormitory Water Filter & Tank Monitor is a clamp-on, no-drill smart lid made for shared student drinking-water dispensers at Druk Gyalpo's Institute (DGI).
Using an `ESP32-WROOM-32D`, a distance sensor, and a DIY light-based water clarity probe, it shows how much water is left and whether the filter needs cleaning on a moving dial pointer.

![Concept Sketch of the Dormitory Water Filter and Tank Monitor](images/water-monitor-sketch.png)

## Why I Selected It
1. It solves an everyday boarding-campus problem by preventing empty dispensers and warning students before a dirty filter affects drinking water.
2. It matches the Bhutan Baccalaureate's *Physical* and *Social Areas of Development* by supporting student health and smarter use of shared campus resources.
3. Every part is already available in the DGI Fab Lab and brings together laser cutting, 3D printing, molding and casting, and PCB milling in one project.

---

## Initial Sketches

![Initial Sketch 1](images/initial-sketch-1.png)

![Initial Sketch 2](images/initial-sketch-2.png)

![Initial Sketch 3](images/initial-sketch-3.png)

---

## 3D Design

### What It Was Made Using
* **3D Modeling Software:** Autodesk Fusion 360 (set to millimeters so parts fit accurately)
* **File Types Exported:** `.STL` (for 3D-printed mounts, water clarity probe body, and silicone seal mold) and `.SVG` / `.DXF` (for flat laser-cut plywood and acrylic layers)

### 3D Modeling Video

<video controls width="100%">
  <source src="videos/water-monitor-3d-design.mp4" type="video/mp4">
  Your browser does not support the video tag. You can [download the video here](videos/water-monitor-3d-design.mp4).
</video>

*Video walkthrough of the 3D modeling process and assembly in Fusion 360.*

---

## Circuit Design

### Tools Used
* **Circuit Simulation:** Wokwi (used to test the `ESP32`, `Half-Size Breadboard`, `Ultrasonic Distance Sensor (HC-SR04)`, water clarity stand-in, `Servo` dial, and `LED`s before building)
* **PCB Design:** KiCad (used to draw and route the single-sided `FR-1` circuit board for the Roland SRM-20)

### Iteration 1: Direct Wiring (Without Breadboard)
The first circuit connects every sensor, resistor, LED, and button straight to the `ESP32` pins with no breadboard.

![Circuit Design Iteration 1 - Direct Wiring Without Breadboard](images/circuit-iteration-1.png)

#### Iteration 1 Pinout Mapping

| ESP32 Pin | Connected Component (Wokwi) |
| :--- | :--- |
| **`VIN` (`5V`)** | `Ultrasonic Distance Sensor (HC-SR04)` (`VCC`) & `Servo` (`V+`) |
| **`3V3`** | `Potentiometer` (`VCC` — stands in for water clarity probe power) |
| **`GND.1`** | `Ultrasonic Distance Sensor (HC-SR04)` (`GND`), `10 kΩ Resistor`, `Potentiometer` (`GND`) |
| **`GND.2`** | `Servo` (`GND`), all 3 `LED`s (`C`), `Pushbutton` (`2.l`) |
| **`D34` (`GPIO34`)** | `Potentiometer` (`SIG` — water clarity reading) |
| **`D25` (`GPIO25`)** | `Ultrasonic Distance Sensor (HC-SR04)` (`TRIG`) |
| **`D26` (`GPIO26`)** | `Ultrasonic Distance Sensor (HC-SR04)` (`ECHO` through `4.99 kΩ` / `10 kΩ` resistors) |
| **`D27` (`GPIO27`)** | `Servo` (`PWM`) |
| **`D14` (`GPIO14`)** | `LED` (Green) through `499 Ω` `Resistor` |
| **`D32` (`GPIO32`)** | `LED` (Blue) through `499 Ω` `Resistor` |
| **`D33` (`GPIO33`)** | `LED` (Red) through `499 Ω` `Resistor` |
| **`D13` (`GPIO13`)** | `Pushbutton` (`1.l`) |

### Iteration 2: With Breadboard (Final for Proposal)
The second and final design adds a `Half-Size Breadboard` so power and ground wires stay neat, resistors and LEDs plug in cleanly, and the circuit is easier to test and troubleshoot.

![Circuit Design Iteration 2 - With Half-Size Breadboard](images/circuit-iteration-2.png)

#### Iteration 2 Pinout Mapping

| ESP32 Pin | Breadboard Rail / Strip | Connected Component (Wokwi) |
| :--- | :--- | :--- |
| **`VIN` (`5V`)** | Top `+` Rail (`tp.1`) | `Ultrasonic Distance Sensor (HC-SR04)` (`VCC`) & `Servo` (`V+`) |
| **`3V3`** | Bottom `+` Rail (`bp.1`) |