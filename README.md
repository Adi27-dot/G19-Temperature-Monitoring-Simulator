# 🌡️ G19 – Temperature Monitoring & Fan-Control Simulator

An interactive, browser-based simulation of a **Temperature Monitoring and Automatic Fan-Control System**, developed as a **First-Year B.Tech Information Technology – Basic Electrical and Electronics Engineering (BEEE) PBL Project**.

The project demonstrates how a temperature sensor, microcontroller, and electronic switching device work together to monitor room temperature and control a cooling fan.

---

## 📌 Project Overview

The system uses a simulated **DS18B20 Digital Temperature Sensor** to monitor room temperature. An Arduino Uno processes the temperature readings and controls a 12V DC fan through an IRLZ44N MOSFET.

The simulator demonstrates automatic fan operation using **hysteresis-based temperature control**, along with manual fan control, real-time visualisation, and performance monitoring.

> ⚠️ All readings and operations are software-generated simulated data.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 🌐 HTML5 | Structure of the web application |
| 🎨 CSS3 | Styling, responsive layout, and themes |
| ⚙️ JavaScript | Simulation logic and temperature calculations |
| 🧊 Three.js (r128) | Interactive 3D visualisation |
| 📊 Canvas 2D | Temperature trend graph and visual fallback |

---

## ✨ Key Features

- 📊 **Interactive Dashboard:** Displays temperature, fan status, fan speed, and MOSFET gate status.
- 🧊 **3D Visualisation:** Interactive virtual room, ceiling fan, temperature sensor, and hardware circuit.
- 🤖 **Automatic Mode:** Controls the fan using configurable temperature thresholds.
- 🎛️ **Manual Mode:** Allows manual fan operation and simulated speed adjustment.
- 🔄 **Hysteresis Control:** Uses separate ON and OFF thresholds to prevent frequent switching.
- 🌡️ **Temperature Monitoring:** Displays readings in Celsius or Fahrenheit.
- 📈 **Live Temperature Graph:** Shows recent temperature trends.
- ⚡ **Thermal Calculations:** Demonstrates temperature changes, cooling behaviour, energy consumption, and estimated electricity cost.
- 🔌 **Hardware Design:** Explains proposed components and the system block diagram.
- 🧪 **Test Cases:** Includes eight simulated test scenarios.
- 📚 **Viva Preparation:** Provides project-related questions and answers.
- 📄 **Report Generation:** Supports printing reports and exporting telemetry data as CSV.
- 📱 **Responsive Interface:** Supports dark and light themes.

---

## 🔌 Proposed Hardware Components

| Component | Purpose |
|---|---|
| 🌡️ DS18B20 Temperature Sensor | Measures temperature digitally |
| 🖥️ Arduino Uno (ATmega328P) | Processes temperature readings |
| ⚡ IRLZ44N MOSFET | Controls the DC fan |
| 🌀 12V DC Fan | Cooling actuator |
| 🔋 1N4007 Flyback Diode | Provides inductive load protection |
| 🔌 LM7805 Voltage Regulator | Provides regulated 5V supply |

---

## ⚙️ Working Principle

The proposed system uses two temperature thresholds:

| Condition | Temperature |
|---|---:|
| 🟢 Fan ON | ≥ 30°C |
| 🔴 Fan OFF | ≤ 27°C |
| 🟡 Hysteresis Band | 27°C – 30°C |

### 🔄 System Operation

1. 🌡️ The temperature sensor measures room temperature.
2. 🖥️ The Arduino processes the temperature reading.
3. ⚡ The MOSFET controls the fan according to the temperature.
4. 🌀 The fan switches ON when the temperature reaches or exceeds 30°C.
5. ❄️ The fan switches OFF when the temperature falls to or below 27°C.

Between 27°C and 30°C, the previous fan state is retained.

This method is called **Hysteresis Control**, which helps prevent frequent ON/OFF switching.

---

## 🧪 Simulated Test Cases

The simulator includes eight test scenarios:

1. 🌡️ Low Temperature
2. 📈 Rising Temperature
3. 🔄 Hysteresis Band
4. 📉 Falling Temperature
5. 🌡️ Temperature Fluctuation
6. 🎛️ Manual Override
7. ⚠️ Overheat Warning
8. 🔄 System Reset

Each test case can be loaded into the simulator to observe the expected system behaviour.

---

## 🚀 How to Run the Project

1. 📥 Clone or download this repository.
2. 📂 Open the project folder.
3. 📄 Locate `index.html`.
4. 🌐 Open `index.html` in a modern web browser.
5. 🎮 Explore the different simulator sections.

> 💡 **Note:** An internet connection is required to load the Three.js library from its CDN for full 3D visualisation. If WebGL is unavailable, the simulator provides a 2D fallback.

---

## ⚠️ Project Limitations

- The temperature model is simplified and is not calibrated to a physical room.
- Energy consumption and electricity cost are based on simulation assumptions.
- No physical hardware prototype has been constructed or tested.
- The 3D circuit is illustrative and is not a verified wiring schematic.
- Manual variable-speed control is a simulation feature; the proposed hardware demonstrates ON/OFF fan control.

---

## 🔮 Future Scope

- 🔌 Implement actual hardware-based fan control using Arduino.
- 🎚️ Add PWM-based variable fan-speed control.
- 📡 Integrate ESP32 and Wi-Fi for remote temperature monitoring.
- 🚶 Add occupancy detection using a PIR sensor.

---

## 👥 Project Information

| Detail | Information |
|---|---|
| 📌 Project | Temperature Monitoring & Fan-Control System |
| 👥 Group | G19 |
| 🏛️ Department | Information Technology |
| 🎓 Year | First Year B.Tech |
| 📚 Subject | Basic Electrical and Electronics Engineering (BEEE) |
| 💻 Project Type | Problem-Based Learning (PBL) |

---

## 📜 Disclaimer

This project is developed for academic and educational purposes.

All displayed readings, graphs, and animations represent **simulated data**, not actual hardware measurements.

---

<p align="center">
  <b>🌡️ Smart Temperature Monitoring | ⚡ Automatic Fan Control | 🧊 Interactive 3D Simulation</b>
  <br><br>
  <i>Developed as part of the BEEE PBL Project – Group G19</i>
</p>
