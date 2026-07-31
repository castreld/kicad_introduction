# ESP32 Modular Interface Board

A simple KiCad hardware project featuring an **ESP32 DevKitC** schematic design integrated with modular pin headers and bypass capacitors for rapid prototyping and peripheral connection.

## 📌 Project Overview

This repository contains the schematic and project files for an ESP32-based breakout board designed in KiCad. The board maps the core pins of the ESP32 DevKitC to structured connector blocks with dedicated power rail distribution.

### Key Components
* **U1:** ESP32-DEVKITC-32D Microcontroller Module
* **J1:** 3-pin connector interface with local decoupling capacitance (`C1`) and 5V/Ground distribution.
* **J2:** 4-pin connector interface paired with filtering capacitor (`C2`) mapped to 3.3V and digital IOs (`IO19`, `IO18`).
* **Power Architecture:** Dual rail distribution (+3.3V and +5V) managed via `PWR_FLAG` definitions to maintain design rule compliance.

---
