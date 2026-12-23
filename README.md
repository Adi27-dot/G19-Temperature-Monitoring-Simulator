<div align="center">

<img src="assets/g19-mark.svg" alt="G19 temperature monitoring simulator logo" width="112" height="112" />

# G19 — Temperature Monitoring & Fan-Control Simulator

**An interactive BEEE learning project demonstrating temperature-based automatic cooling.**

[**Launch Live Simulator**](https://adi27-dot.github.io/G19-Temperature-Monitoring-Simulator/) · [View Source](https://github.com/Adi27-dot/G19-Temperature-Monitoring-Simulator)

![Simulation](https://img.shields.io/badge/Project-Software%20Simulation-0ea5e9)
![Interactive](https://img.shields.io/badge/Experience-Interactive-8b5cf6)
![Control](https://img.shields.io/badge/Control-Hysteresis-06b6d4)
![Visualisation](https://img.shields.io/badge/Visualisation-3D%20%2B%202D-6366f1)
![Course](https://img.shields.io/badge/Subject-BEEE-0ea5e9)
![Group](https://img.shields.io/badge/Group-G19-0ea5e9)
![Status](https://img.shields.io/badge/Hardware-Not%20Connected-f59e0b)

</div>

---

## 🌡️ Overview

G19 is a browser-based educational simulator for a temperature monitoring and fan-control system. It combines an interactive dashboard, a Three.js 3D scene, live simulated telemetry, temperature graphs, thermal calculations and learning material.

The application models a proposed system using a DS18B20 temperature sensor, Arduino Uno, MOSFET and DC fan. **The browser application is a simulation only; it does not read a physical sensor or control connected hardware.**

## ✨ Features

- **Live simulation dashboard:** temperature, fan state, run time, switching count and telemetry.
- **3D visualisation:** interactive scene with orbit controls and component inspection.
- **Automatic and manual modes:** compare threshold-based control with manual fan operation.
- **Hysteresis control:** default fan ON at 30°C and OFF at 27°C.
- **Temperature graph:** view recent simulated temperature behaviour.
- **Thermal and energy calculations:** explore simplified model values and estimated operating cost.
- **Eight test scenarios:** low, rising, hysteresis band, falling, fluctuating, manual override, overheat warning and reset.
- **CSV export and printable report:** save the generated simulation history or print a summary.
- **Learning resources:** hardware design, system flow, algorithm, limitations and viva questions.
- **Responsive interface:** adapts to desktop and mobile browser sizes.
- **2D fallback:** a simplified visual is provided when the 3D renderer cannot initialise.

## ⚙️ Control Principle

The simulator uses a hysteresis band to avoid rapid fan switching around one threshold.

| Temperature condition | Automatic fan response |
|---|---|
| At or above 30°C | Switch ON |
| Between 27°C and 30°C | Keep the previous state |
| At or below 27°C | Switch OFF |

The ON and OFF thresholds can be adjusted in the simulator. The overheat alert is a separate educational warning.

## 🔌 Proposed Hardware Arrangement

```text
DS18B20 temperature sensor
          │
          ▼
      Arduino Uno
          │
          ▼
      MOSFET driver
          │
          ▼
       12V DC fan
```

| Component | Intended role |
|---|---|
| DS18B20 | Temperature sensing |
| Arduino Uno (ATmega328P) | Reads and processes the sensor value |
| IRLZ44N MOSFET | Switches the fan load |
| 12V DC fan | Cooling |
| 1N4007 diode | Illustrative flyback protection |
| LM7805 regulator | Illustrative voltage regulation |

> **Hardware note:** This is the proposed educational design shown in the project material. The circuit has not been physically verified as part of this browser simulator. Check component datasheets and obtain qualified supervision before building any real circuit.

## 🧰 Technology Stack

| Technology | Use |
|---|---|
| HTML5 | Page structure |
| CSS3 | Responsive interface and themes |
| JavaScript | Simulation logic, controls and telemetry |
| Three.js r128 | 3D visualisation |
| Canvas 2D | Temperature graph and fallback visuals |

The Three.js library is loaded from a CDN. An internet connection is therefore required for the full 3D experience when running the project locally. The simulator includes a simplified fallback if the 3D renderer is unavailable.

## 🚀 Run Locally

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in a modern browser.
4. For the full 3D scene, connect to the internet so the Three.js CDN library can load.

No build step is required.

## 📁 Repository Structure

```text
G19-Temperature-Monitoring-Simulator/
├── assets/
│   └── g19-mark.svg       # Project logo and SVG favicon
├── index.html             # Complete simulator application
├── README.md              # Project documentation
├── robots.txt             # Crawler guidance
└── sitemap.xml            # Public page sitemap
```

## 🎓 Academic Project Information

| Detail | Information |
|---|---|
| Project group | G19 |
| Department | Information Technology |
| Programme | First Year B.Tech |
| Subject | Basic Electrical and Electronics Engineering (BEEE) |
| Project type | Problem-Based Learning (PBL) |


## 👥 Contributors

Thanks to the contributors associated with this project:

- [ashishnagare](https://github.com/ashishnagare)
- [parvatsanskruti](https://github.com/parvatsanskruti)
- [shindeakanksha158-lgtm](https://github.com/shindeakanksha158-lgtm)


## ♿ Accessibility & Motion Preferences

- Keyboard users receive a clear focus outline when navigating interactive controls.
- The interface respects the operating system's reduced-motion preference by minimizing CSS animation and transition effects.
- Interactive controls should continue to be checked with keyboard-only navigation and assistive technology as the project evolves.


## ⚠️ Limitations

- Temperature values are generated by the software model, not a physical DS18B20 sensor.
- No Arduino, MOSFET, fan or other physical hardware is connected to the application.
- Energy and cost values are estimates based on simplified assumptions.
- The proposed circuit is illustrative and has not been validated through a physical prototype.
- Manual fan speed is simulated in software; the proposed hardware description focuses on ON/OFF switching.

## 🔮 Possible Future Work

- Connect a real temperature sensor and microcontroller.
- Add a properly designed and tested PWM fan-control stage.
- Introduce ESP32-based telemetry and remote monitoring.
- Add persistent data logging and expanded performance analysis.

## 📚 Learning Outcomes

This project demonstrates temperature monitoring concepts, hysteresis control, basic electronic components, simulated telemetry, interactive visualisation and browser-based application development.

## 📝 Disclaimer

This project is intended for educational demonstration. All readings, graphs, calculations, animations and hardware actions shown in the application are simulated. It must not be treated as a tested hardware controller or as instructions to connect a real electrical circuit.

---

<div align="center">

**G19 · Temperature Monitoring & Fan-Control Simulator**

[Open the simulator](https://adi27-dot.github.io/G19-Temperature-Monitoring-Simulator/)

</div>
