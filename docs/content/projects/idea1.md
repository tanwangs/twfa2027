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

![Circuit Design Iteration 1 - Direct Wiring Without Breadboard](../../images/design1.png)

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

![Circuit Design Iteration 2 - With Half-Size Breadboard](![Circuit Design Iteration 2 - With Half-Size Breadboard](../../images/design2.png))

#### Iteration 2 Pinout Mapping

| ESP32 Pin | Breadboard Rail / Strip | Connected Component (Wokwi) |
| :--- | :--- | :--- |
| **`VIN` (`5V`)** | Top `+` Rail (`tp.1`) | `Ultrasonic Distance Sensor (HC-SR04)` (`VCC`) & `Servo` (`V+`) |
| **`3V3`** | Bottom `+` Rail (`bp.1`) | `Potentiometer` (`VCC` — stands in for water clarity probe power) |
| **`GND.1` & `GND.2`** | Top & Bottom `-` Rails (`tn.1`, `bn.1`) | Shared ground for all sensors, `LED`s, `Pushbutton`, and `Servo` (linked at `tn.25`–`bn.25`) |
| **`D34` (`GPIO34`)** | Direct Jumper | `Potentiometer` (`SIG` — water clarity reading) |
| **`D25` (`GPIO25`)** | Direct Jumper | `Ultrasonic Distance Sensor (HC-SR04)` (`TRIG`) |
| **`D26` (`GPIO26`)** | Top Strip (`6t.a`) | `Ultrasonic Distance Sensor (HC-SR04)` (`ECHO` through `4.99 kΩ` / `10 kΩ` resistors) |
| **`D27` (`GPIO27`)** | Direct Jumper | `Servo` (`PWM`) |
| **`D14` (`GPIO14`)** | Bottom Strip (`12b.j`) | `LED` (Green) through `499 Ω` `Resistor` (`Full / Clean`) |
| **`D32` (`GPIO32`)** | Bottom Strip (`17b.j`) | `LED` (Blue) through `499 Ω` `Resistor` (`Refill`) |
| **`D33` (`GPIO33`)** | Bottom Strip (`22b.j`) | `LED` (Red) through `499 Ω` `Resistor` (`Clean Filter`) |
| **`D13` (`GPIO13`)** | Bottom Strip (`27b.j`) | `Pushbutton` (`1.l` to `2.l` on `GND` to save full/clean readings) |

The final Wokwi layout is stored in [`diagram.json`](files/diagram.json) (**14 parts**, **43 connections**):

* **Top Power Rows (`tp` / `tn`):** Share `5V` and `GND` with the `HC-SR04`, `Servo`, and the `4.99 kΩ` / `10 kΩ` resistors (which step the `5V` `ECHO` signal down to a safe `3.3V`) across columns `4`, `6`, and `8`.
* **Bottom Power Rows (`bp` / `bn`):** Share `3.3V` and `GND` with the water clarity `Potentiometer`, the three status `LED`s with their `499 Ω` resistors, and the `Pushbutton` across columns `12`–`29`.

### Required Components (Final Design)

| COMPONENT | QUANTITY | PURPOSE |
| :--- | :---: | :--- |
| **`ESP32`** | 1 | Main controller that reads both sensors and controls the dial pointer and LEDs |
| **`Half-Size Breadboard`** | 1 | Plug-in test board that shares `5V`, `3.3V`, and `GND` power and holds the resistors, LEDs, and button |
| **`Ultrasonic Distance Sensor (HC-SR04)`** | 1 | Measures how far down the water surface is without touching the drinking water |
| **`Potentiometer`** *(or **`Photoresistor (LDR) Sensor`**)* | 1 | Stands in for the DIY IR light-based probe that checks how clear or cloudy the water is |
| **`Servo`** | 1 | Turns the wooden dial pointer between `Full`, `Refill`, and `Clean Filter` |
| **`LED`** (Green, Blue, Red) | 3 | Lights up to show tank status from across the room |
| **`Pushbutton`** | 1 | Saves the current water height and clarity as the "Full & Clean" starting point |
| **`Resistor`** (`499 Ω`, `4.99 kΩ`, `10 kΩ`) | 5 | Three `499 Ω` resistors protect the LEDs; the `4.99 kΩ` and `10 kΩ` pair lowers `ECHO` from `5V` to `3.3V` |

---

## Simulation

!!! note "Built-In Wokwi Features"
    In Wokwi, the **Serial Monitor** is already built into the bottom screen panel—you do not add it as a part. It turns on whenever the code runs `Serial.begin(115200)`. Power pins (`VIN`, `3V3`, `GND`) and the `EN` / `BOOT` buttons are also built into the virtual `ESP32` board.

### Library Needed (`libraries.txt`)
Add this library in Wokwi's `libraries.txt` tab (or in the Arduino Library Manager). `Preferences.h` is already included with the `ESP32` board package:

```text
ESP32Servo
```

### Code (`sketch.ino`)
Click the box below to expand or close the full `ESP32` program. It works the same way in Wokwi and on the custom milled PCB.

??? note "Click to expand / close: ESP32 Code (sketch.ino)"
    ```cpp
    /*
     * Dormitory Water Filter & Tank Monitor (DGI Fab Academy)
     * Parts: ESP32-WROOM-32D, HC-SR04, DIY Water Clarity Probe, SG90 Servo, 3x LEDs, Setup Button
     * Works in both Wokwi (diagram.json) and on the custom milled PCB
     */

    #include <ESP32Servo.h>
    #include <Preferences.h>

    // -------------------- Pin Numbers --------------------
    const int PIN_US_TRIG    = 25;  // HC-SR04 Trigger
    const int PIN_US_ECHO    = 26;  // HC-SR04 Echo (through 4.99k / 10k resistors for safe 3.3V)
    const int PIN_CLARITY    = 34;  // Light sensor / water clarity probe (or Wokwi Potentiometer)
    const int PIN_SERVO_DIAL = 27;  // SG90 Servo dial pointer
    const int PIN_LED_GREEN  = 14;  // Green LED: Full & Clean
    const int PIN_LED_BLUE   = 32;  // Blue LED: Refill Tank
    const int PIN_LED_RED    = 33;  // Red LED: Clean Filter
    const int PIN_BTN_SAVE   = 13;  // Button to save current water as "Full & Clean"

    // -------------------- Tank & Sensor Limits --------------------
    const float TANK_EMPTY_DIST_CM   = 30.0;  // Distance (cm) from lid to empty tank bottom
    const float DEFAULT_FULL_DIST_CM = 4.0;   // Distance (cm) from lid to water when full (>3 cm gap)
    const int   REFILL_LIMIT_PCT     = 25;    // Turn on Blue "Refill" LED at or below 25%

    // Water clarity (0 to 4095): clear water gives a high number; cloudy water gives a low number
    const int DEFAULT_CLEAN_READING  = 3200;  // Starting value for clean water
    const int CLOUDY_DROP_LIMIT      = 700;   // Turn on Red "Clean Filter" LED if reading drops this much

    // -------------------- Dial Pointer Angles --------------------
    // Adjust (0-180) so the wooden pointer lines up with your laser-cut labels
    const int ANGLE_FULL         = 145;  // Top-left: FULL
    const int ANGLE_REFILL       = 175;  // Bottom-left: REFILL
    const int ANGLE_CLEAN_FILTER = 35;   // Right: CLEAN FILTER

    // -------------------- Saved Settings --------------------
    Servo dialServo;
    Preferences prefs;

    float fullWaterDistCm   = DEFAULT_FULL_DIST_CM;
    int   cleanWaterReading = DEFAULT_CLEAN_READING;
    int   lastServoAngle    = -1;

    unsigned long lastReadMs = 0;
    const unsigned long READ_INTERVAL_MS = 500;  // Check sensors twice per second

    // -------------------- Read Water Distance (Average of 5) --------------------
    float readUltrasonicCm() {
      float total = 0.0;
      int validSamples = 0;

      for (int i = 0; i < 5; i++) {
        digitalWrite(PIN_US_TRIG, LOW);
        delayMicroseconds(2);
        digitalWrite(PIN_US_TRIG, HIGH);
        delayMicroseconds(10);
        digitalWrite(PIN_US_TRIG, LOW);

        long duration = pulseIn(PIN_US_ECHO, HIGH, 30000);  // Wait up to 30 ms for echo
        if (duration > 0) {
          float cm = (duration * 0.0343f) / 2.0f;
          total += cm;
          validSamples++;
        }
        delay(15);
      }

      if (validSamples == 0) return TANK_EMPTY_DIST_CM;
      return total / validSamples;
    }

    // -------------------- Read Water Clarity (Average of 10) --------------------
    int readWaterClarity() {
      long sum = 0;
      for (int i = 0; i < 10; i++) {
        sum += analogRead(PIN_CLARITY);
        delay(2);
      }
      return sum / 10;
    }

    // -------------------- Move Dial Smoothly --------------------
    void setDialAngle(int targetAngle) {
      targetAngle = constrain(targetAngle, 0, 180);
      // Skip tiny 1-degree changes so the servo does not shake or buzz
      if (abs(targetAngle - lastServoAngle) >= 2) {
        dialServo.write(targetAngle);
        lastServoAngle = targetAngle;
      }
    }

    // -------------------- Switch Status LEDs --------------------
    void setStatusLeds(bool greenOn, bool blueOn, bool redOn) {
      digitalWrite(PIN_LED_GREEN, greenOn ? HIGH : LOW);
      digitalWrite(PIN_LED_BLUE,  blueOn  ? HIGH : LOW);
      digitalWrite(PIN_LED_RED,   redOn   ? HIGH : LOW);
    }

    // -------------------- Save Current Water as "Full & Clean" --------------------
    void saveStartingPoint() {
      Serial.println("\n[SAVING] Recording current water height and clarity as FULL & CLEAN...");

      // Blink all 3 LEDs to confirm
      for (int i = 0; i < 3; i++) {
        setStatusLeds(true, true, true);
        delay(120);
        setStatusLeds(false, false, false);
        delay(120);
      }

      float measuredDist  = readUltrasonicCm();
      int measuredClarity = readWaterClarity();

      // Keep full distance safely away from the sensor's 2 cm blind spot
      if (measuredDist >= 2.5f && measuredDist < (TANK_EMPTY_DIST_CM - 3.0f)) {
        fullWaterDistCm = measuredDist;
      }
      if (measuredClarity > 500) {
        cleanWaterReading = measuredClarity;
      }

      // Save to built-in memory so it stays after power off
      prefs.begin("water-mon", false);
      prefs.putFloat("fullDist", fullWaterDistCm);
      prefs.putInt("cleanRead", cleanWaterReading);
      prefs.end();

      Serial.printf("[SAVED] Full Distance = %.1f cm | Clean Water Reading = %d\n\n",
                    fullWaterDistCm, cleanWaterReading);
    }

    // -------------------- Setup --------------------
    void setup() {
      Serial.begin(115200);

      pinMode(PIN_US_TRIG, OUTPUT);
      pinMode(PIN_US_ECHO, INPUT);
      pinMode(PIN_LED_GREEN, OUTPUT);
      pinMode(PIN_LED_BLUE, OUTPUT);
      pinMode(PIN_LED_RED, OUTPUT);
      pinMode(PIN_BTN_SAVE, INPUT_PULLUP);

      analogReadResolution(12);  // Reading range: 0 to 4095

      // Load saved starting point (or use defaults)
      prefs.begin("water-mon", true);
      fullWaterDistCm   = prefs.getFloat("fullDist", DEFAULT_FULL_DIST_CM);
      cleanWaterReading = prefs.getInt("cleanRead", DEFAULT_CLEAN_READING);
      prefs.end();

      // Start the SG90 servo
      dialServo.setPeriodHertz(50);
      dialServo.attach(PIN_SERVO_DIAL, 500, 2400);

      // Quick startup test of all 3 LEDs and dial positions
      setStatusLeds(true, false, false);
      setDialAngle(ANGLE_FULL);
      delay(350);
      setStatusLeds(false, true, false);
      setDialAngle(ANGLE_REFILL);
      delay(350);
      setStatusLeds(false, false, true);
      setDialAngle(ANGLE_CLEAN_FILTER);
      delay(350);
      setStatusLeds(false, false, false);

      Serial.println("=== Dormitory Water Filter & Tank Monitor Ready ===");
      Serial.printf("Loaded -> Full Distance: %.1f cm | Clean Water Reading: %d\n",
                    fullWaterDistCm, cleanWaterReading);
    }

    // -------------------- Main Loop --------------------
    void loop() {
      // Check if the save button is pressed
      if (digitalRead(PIN_BTN_SAVE) == LOW) {
        delay(50);  // Ignore quick button bounce
        if (digitalRead(PIN_BTN_SAVE) == LOW) {
          saveStartingPoint();
          while (digitalRead(PIN_BTN_SAVE) == LOW) {
            delay(10);  // Wait until the button is released
          }
        }
      }

      // Check sensors every half second
      if (millis() - lastReadMs >= READ_INTERVAL_MS) {
        lastReadMs = millis();

        float distCm       = readUltrasonicCm();
        int clarityReading = readWaterClarity();

        // Turn distance into water percentage (0% empty, 100% full)
        float clampedDist = constrain(distCm, fullWaterDistCm, TANK_EMPTY_DIST_CM);
        int waterPct = map((long)(clampedDist * 10),
                           (long)(TANK_EMPTY_DIST_CM * 10),
                           (long)(fullWaterDistCm * 10),
                           0, 100);
        waterPct = constrain(waterPct, 0, 100);

        bool filterDirty = (clarityReading < (cleanWaterReading - CLOUDY_DROP_LIMIT));
        bool needsRefill = (waterPct <= REFILL_LIMIT_PCT);

        String statusText;

        // 1st priority: Dirty or cloudy water
        if (filterDirty) {
          setStatusLeds(false, false, true);    // Red LED
          setDialAngle(ANGLE_CLEAN_FILTER);     // Dial -> CLEAN FILTER
          statusText = "CLEAN FILTER (Water Is Cloudy)";
        }
        // 2nd priority: Low water level
        else if (needsRefill) {
          setStatusLeds(false, true, false);    // Blue LED
          setDialAngle(ANGLE_REFILL);           // Dial -> REFILL
          statusText = "REFILL TANK (Low Water)";
        }
        // Normal: Clean water and enough left
        else {
          setStatusLeds(true, false, false);    // Green LED
          int gaugeAngle = map(waterPct, REFILL_LIMIT_PCT, 100, ANGLE_REFILL, ANGLE_FULL);
          setDialAngle(gaugeAngle);
          statusText = "FULL / CLEAN";
        }

        // Show live readings in the Serial Monitor
        Serial.printf("Dist: %5.1f cm | Level: %3d%% | Clarity: %4d | Status: %s\n",
                      distCm, waterPct, clarityReading, statusText.c_str());
      }
    }
    ```

### How to Test in Wokwi
Open the Serial Monitor (`115200` baud) and check all four behaviors:

1. **Full & Clean (Green LED):** Move the `HC-SR04` slider to `4–10 cm` and turn the `Potentiometer` toward `3V3` (reading above `2500`). The `Servo` moves smoothly between `REFILL` and `FULL` with the **Green LED** on.
2. **Low Water (Blue LED):** Move the `HC-SR04` slider past `24 cm` (`25%` or less). The dial swings to `175°` (`REFILL`) and the **Blue LED** turns on.
3. **Cloudy Water (Red LED):** Turn the `Potentiometer` down toward `GND` (acts like cloudy water blocking the IR light). Even if the tank is full, the dial swings to `35°` (`CLEAN FILTER`) and the **Red LED** turns on.
4. **Save Button (`D13`):** Press the `Pushbutton` to blink all three LEDs and save the current water height and clarity as the new "Full & Clean" starting point.

---

## Project Progress
- Initial hand-drawn sketches: :hourglass_flowing_sand: pending upload
- Main concept sketch (`ESP32-WROOM-32D`, 3 LEDs, water clarity probe): :white_check_mark: completed
- DGI lab parts check & pin list: :white_check_mark: completed
- Circuit Iteration 1 (direct wiring) & Iteration 2 (final with breadboard): :white_check_mark: completed
- Working `ESP32` code & Wokwi test steps: :white_check_mark: completed
- 3D modeling video in Fusion 360 & print/cut file export (`.STL`, `.SVG`/`.DXF`): :hourglass_flowing_sand: planned
- Physical build (PCB milling on Roland SRM-20, 3D printing, laser cutting, silicone seal): :hourglass_flowing_sand: planned