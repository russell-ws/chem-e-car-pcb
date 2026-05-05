# UBC Chem-E-Car Controller PCB

**Designed by:** Michael Tan and Russell Sumarno
**Team:** UBC Chem-E-Car — Electrical Subteam  
**Competition:** AIChE Chem-E-Car Regional & National Competitions  
**Results:** 1st place (2022, 2023, 2025) | 2nd place (2024)

## About

This repository contains the design files for the custom Arduino-based PCB developed for UBC's Chem-E-Car competition vehicle. The board serves as the brain of an autonomous shoe-box sized car that must travel a precise distance announced only 1 hour before competition.

## PCB Overview

The board connects an Arduino Nano microcontroller to sensors and actuators, integrating:

- **Motor control** — DRV8231A H-bridge motor driver
- **MOSFET switching** — NTF3055L ball valve control for precise stopping mechanism
- **Adjustable voltage regulator** — LDL1117S50R 5V regulation for onboard electronics
- **Sensor interfaces** — I2C connection ports and headers for all Arduino pins
- **Expansion port** — bit-shifter output extender for additional I/O

## Assembly

The board was assembled using both **through-hole** and **surface mount (SMD)** soldering techniques. SMD components include 0805 and 1206 capacitors and resistors. The PCB was manufactured by JLCPCB.

## Repository Contents

- `/exports` — Schematic and PCB layout screenshots
- `/bom` — Bill of materials
- `PCB_Article.pdf` — Full technical write-up including schematic, BOM, and manufacturing notes

## Tools Used

- Altium Designer (PCB design)
- Arduino IDE (firmware)
- JLCPCB (PCB manufacturing)
