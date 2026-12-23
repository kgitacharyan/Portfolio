# portfolio
Personal portfolio featuring case studies of my 4 embedded systems internship projects at decodelab using ESP32, C++, and Wokwi.

# IOT Internship Portfolio

Personal portfolio website containing detailed case studies for all **4 embedded systems internship projects** completed at **decodelab**, built around **ESP32**, **C++**, hardware simulation in **Wokwi**, and structured firmware validation.

- **Live Portfolio URL:** `https://kgitacharyan.github.io/portfolio/`
- **GitHub Repository:** `https://github.com/kgitacharyan/portfolio`

---

## Overview

This repository hosts a single-page portfolio (`index.html`) designed to present each internship deliverable as a case study rather than just a title—covering the problem statement, hardware/firmware architecture, threshold/safety logic, verification method, and key engineering takeaways.

### Core Skills Demonstrated
- **Microcontroller Firmware:** ESP32 programming in C++, GPIO pinning, digital & analog sensor handling
- **Signal Processing & Control:** ADC sampling, Exponential Moving Average (EMA) filtering, closed-loop threshold logic, relay actuation
- **Connectivity & Reliability:** IoT telemetry payload structuring, interrupt-driven edge safety, deterministic fault handling
- **Simulation & Documentation:** Wokwi circuit prototyping, Serial Monitor debugging, GitHub Pages deployment

---

## Internship Project Case Studies

### 1. Smart Environmental Monitor
- **Focus:** Continuous ambient temperature and humidity monitoring with visual threshold alerts.
- **Architecture & Components:** ESP32, DHT22 sensor, I2C LCD display, red alert LED with 220Ω current-limiting resistor.
- **Verification:** Validated sensor reads, I2C display formatting, threshold trigger behavior, and Serial Monitor logs in Wokwi.

### 2. Automated Irrigation Controller Actuator Logic
- **Focus:** Closed-loop soil moisture monitoring and automated relay-driven pump control.
- **Architecture & Components:** ESP32, analog moisture input / potentiometer on `GPIO34`, EMA ADC filtering, relay module on `GPIO26`.
- **Verification:** Reduced analog noise and false relay chatter before switching actuator states, confirmed via Wokwi simulation and serial telemetry.

### 3. Cloud-Connected Security Node IoT Telemetry
- **Focus:** Remote status reporting and event visibility for security/intrusion nodes.
- **Architecture & Components:** ESP32 firmware, sensor state detection, structured telemetry payloads (JSON / MQTT or HTTP style reporting).
- **Verification:** Checked event transitions, alert states, and payload consistency across simulated network updates.

### 4. Edge Computing Smart Home Appliance Interrupt Safety
- **Focus:** Low-latency local fault protection for high-load appliances without waiting on cloud round-trips.
- **Architecture & Components:** ESP32, interrupt service routines (ISR), relay cutoff control, safe post-fault recovery/reset logic.
- **Verification:** Tested deterministic shutoff response under simulated fault conditions and verified clean state recovery.

---

## Repository Structure

```text
portfolio/
├── index.html   # Portfolio website with all 4 internship project case studies
└── README.md    # Documentation, project summaries, and live links
