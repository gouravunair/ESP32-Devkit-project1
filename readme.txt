# ESP32 DevKit PCB Design

## Overview

This project is a custom ESP32 Development Board designed in KiCad. The design is based on the official Espressif ESP32 DevKit reference schematic and PCB design practices. It provides the essential circuitry required for programming, power management, USB communication, and GPIO access for embedded system development.

## Features

- ESP32-WROOM module
- USB interface for programming and serial communication
- 3.3 V power supply
- EN (Reset) and BOOT buttons
- Power and status LEDs
- Complete decoupling capacitor network
- GPIO breakout headers
- Auto-reset programming circuit
- Ground plane for improved signal integrity

## Software Used

- KiCad 10

## Components

- ESP32-WROOM Module
- USB Connector
- Voltage Regulator (3.3 V)
- USB-to-UART Interface
- Push Buttons (EN and BOOT)
- LEDs
- Resistors
- Ceramic Capacitors
- Pin Headers
- Crystal Oscillator (if applicable)

## PCB Specifications

- 2-layer PCB
- Surface Mount (SMD) components
- Mixed 0402 and 0603 passive components
- Ground copper pour
- USB connector edge cut integrated into board outline

## Design Process

1. Created schematic from the Espressif reference design.
2. Assigned footprints to all schematic components.
3. Generated the PCB layout.
4. Placed components following recommended layout practices.
5. Routed power and signal traces.
6. Added ground copper zones.
7. Created the board outline on the Edge.Cuts layer.
8. Performed Design Rule Check (DRC) and corrected footprint and routing issues.

## Challenges Encountered

- Incorrect passive footprints (01005 instead of 0402) caused multiple clearance violations.
- USB connector edge cut required integration with the board outline.
- SnapEDA ESP32 footprint generated annular width and drill size warnings due to manufacturer-specific thermal vias.
- Routing adjustments were required to reduce solder mask bridge violations.

## Repository Structure

```
.
├── Schematic
├── PCB Layout
├── Footprints
├── Symbols
├── 3D Models
├── Manufacturing Files
└── README.md
```

## Future Improvements

- Complete DRC with zero remaining violations.
- Generate Gerber and drill files.
- Assemble and test the hardware.
- Validate USB programming and GPIO functionality.

## References

- Espressif ESP32 Hardware Design Guidelines
- Espressif ESP32 DevKit Reference Design
- KiCad Official Libraries
- SnapEDA Component Library

## Author

**Gourav U Nair**

Bachelor of Technology (Electronics and Communication Engineering)
