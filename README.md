# 🌡️ G19 – Temperature Monitoring & Fan-Control Simulator

### 🌐 Live Demo
🚀 **[Open Temperature Monitoring & Fan-Control Simulator](https://adi27-dot.github.io/G19-Temperature-Monitoring-Simulator/)**

A browser-based **Temperature Monitoring and Automatic Fan-Control Simulation System** developed using HTML, CSS, JavaScript, and Three.js.

This project demonstrates how temperature monitoring and automatic cooling systems work through an interactive dashboard, 3D visualisation, and real-time simulation.

---

## 📌 Project Overview

The Temperature Monitoring & Fan-Control Simulator is an educational project designed to demonstrate an automatic cooling system.

The system monitors simulated temperature readings and controls the fan according to predefined temperature thresholds.

The proposed hardware system consists of a DS18B20 temperature sensor, Arduino Uno, MOSFET, and DC fan.

A browser-based simulation has been developed to demonstrate the working principle without requiring a physical hardware setup.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the application |
| CSS3 | Styling and responsive interface |
| JavaScript | Simulation logic and functionality |
| Three.js (r128) | 3D visualisation |
| Canvas 2D | Graphs and visualisation fallback |

---

## ✨ Key Features

### 📊 1. Interactive Dashboard
- Displays current temperature.
- Shows fan status.
- Displays system running time.
- Tracks fan switching count.
- Provides important simulation information.

### 🌀 2. 3D Visualisation
- Interactive 3D simulation environment.
- Visual representation of the cooling system.
- Animated fan operation.
- Hardware and system visualisation.

### 🌡️ 3. Temperature Monitoring
- Simulated temperature readings.
- Continuous temperature updates.
- Temperature monitoring through an interactive interface.
- Graphical representation of temperature changes.

### ⚙️ 4. Automatic and Manual Modes
- Automatic fan control based on temperature.
- Manual fan control for testing.
- Demonstration of different operating conditions.

### 🔄 5. Hysteresis Control
- Fan switches ON when temperature reaches 30°C.
- Fan switches OFF when temperature falls to 27°C.
- Helps demonstrate stable temperature-based switching.

### 📈 6. Temperature Graph
- Displays temperature variations.
- Shows changes during simulation.
- Helps analyse system behaviour.

### 🧮 7. Thermal Calculations
- Demonstrates temperature-related calculations.
- Provides additional information about system performance.

### 🔌 8. Hardware Design
- Illustrates the proposed hardware arrangement.
- Demonstrates the connection between the temperature sensor, Arduino, MOSFET, and fan.

### 🧪 9. Test Cases
Includes eight simulated test cases to demonstrate different operating conditions.

### 📄 10. Report Generation
- Generates a simulation report.
- Supports CSV telemetry export.
- Provides recorded simulation information.

### 🎓 11. Viva Preparation
- Includes project-related questions and answers.
- Helps understand the working principle and implementation.

### 📱 12. Responsive Interface
- User-friendly interface.
- Supports different screen sizes.
- Designed for desktop and mobile browsers.

---

## 🔌 Proposed Hardware Components

| Component | Purpose |
|---|---|
| DS18B20 Temperature Sensor | Measures temperature |
| Arduino Uno (ATmega328P) | Processes temperature readings |
| IRLZ44N MOSFET | Controls the fan |
| 12V DC Fan | Provides cooling |
| 1N4007 Diode | Flyback protection |
| LM7805 Voltage Regulator | Voltage regulation |

**Proposed Hardware Block:**

```text
DS18B20 Temperature Sensor
           ↓
      Arduino Uno
           ↓
       MOSFET
           ↓
       12V DC Fan
```

*Note: The above represents the proposed hardware system. The current project demonstrates its working through software simulation.*

---

## ⚙️ Working Principle

The system demonstrates temperature-based automatic fan control.

1. The temperature sensor in the proposed hardware measures the surrounding temperature.
2. The Arduino processes the temperature reading.
3. The controller checks the temperature against predefined thresholds.
4. The MOSFET controls the DC fan.
5. The simulation displays the temperature and fan status.

### Temperature Control Logic

| Temperature Condition | Fan Status |
|---|---|
| Temperature below 27°C | OFF |
| Temperature reaches 30°C | ON |
| Temperature between 27°C and 30°C | Maintains previous state |
| Temperature falls to 27°C | OFF |

### Hysteresis Control

The system uses a hysteresis range of **27°C–30°C**.

- Fan ON threshold: 30°C
- Fan OFF threshold: 27°C

This prevents unnecessary rapid switching when the temperature fluctuates near the control threshold.

---

## 🧪 Simulation Test Cases

The project includes eight test cases:

| Test Case | Description |
|---|---|
| 1. Low Temperature | Checks fan operation at low temperature |
| 2. Rising Temperature | Demonstrates fan activation as temperature increases |
| 3. Hysteresis Band | Checks fan behaviour between 27°C and 30°C |
| 4. Falling Temperature | Demonstrates fan deactivation as temperature decreases |
| 5. Fluctuating Temperature | Checks system response to temperature variations |
| 6. Manual Override | Demonstrates manual fan control |
| 7. Overheat Warning | Demonstrates an over-temperature warning |
| 8. System Reset | Resets the simulation to its initial state |

---

## ▶️ How to Run the Project

### Method 1: Run Directly from GitHub Pages

1. Open the Live Demo link.
2. Wait for the simulator to load.
3. Explore the dashboard and simulation features.

🌐 **[Launch Live Simulator](https://adi27-dot.github.io/G19-Temperature-Monitoring-Simulator/)**

### Method 2: Run Locally

1. Download or clone this repository.
2. Locate the `index.html` file.
3. Open it in a modern web browser.
4. Start exploring the simulator.

**Note:** An internet connection is required for loading the Three.js library through its CDN. A 2D fallback is available when WebGL is unavailable.

---

## ⚠️ Project Limitations

- The project uses simulated temperature readings rather than an actual temperature sensor.
- No physical hardware prototype is connected to the application.
- Energy consumption and cost calculations use simplified assumptions.
- The illustrated circuit represents a proposed design and has not been physically verified.
- Manual variable-speed fan control is a software simulation; the proposed hardware control demonstrates ON/OFF operation.

---

## 🚀 Future Scope

The project can be enhanced with the following improvements:

- Integration with an actual Arduino Uno.
- Real-time temperature monitoring using a DS18B20 sensor.
- PWM-based fan speed control.
- ESP32-based Wi-Fi monitoring.
- IoT-based remote monitoring.
- PIR sensor integration for occupancy detection.
- Improved data logging and system analytics.

---

## 👥 Project Information

| Detail | Information |
|---|---|
| Project Title | Temperature Monitoring & Fan-Control Simulator |
| Group | G19 |
| Department | Information Technology |
| Academic Year | First Year B.Tech |
| Subject | Basic Electrical and Electronics Engineering (BEEE) |
| Project Type | Problem-Based Learning (PBL) |

---

## 📚 Learning Outcomes

Through this project, we explored:

- Basic temperature monitoring concepts.
- Automatic fan-control mechanisms.
- Hysteresis-based control systems.
- Basic electronic components and their functions.
- HTML, CSS, and JavaScript development.
- Three.js-based 3D visualisation.
- Simulation and testing of different operating conditions.

---

## ⚖️ Disclaimer

This project is developed for educational and demonstration purposes.

All temperature readings, graphs, animations, and hardware operations displayed in the application are simulated. The application does not currently control a physically connected temperature sensor, Arduino, or cooling fan.

---

## ⭐ Support

If you find this project interesting, consider giving the repository a ⭐ on GitHub!
