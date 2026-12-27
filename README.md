# 555 Timer LED Blinking Circuit (KiCad)

This repository contains the KiCad design files and documentation for a 555 timer based LED blinking circuit.

## Project overview
The NE555 timer is configured as an astable oscillator. Its output periodically switches an LED on and off. The design includes the schematic, PCB layout, project settings, bill of materials, and a short project report.

## Components
- NE555P timer IC
- Resistors: 1 kΩ, 68 kΩ, and 330 Ω
- Capacitors: 10 µF and 10 nF
- LED
- 2-pin power connector

## Open the project
1. Download or clone this repository.
2. Open `LED_Blinking_Circuit.kicad_pro` in KiCad.
3. Open the schematic or PCB editor from the project manager.

## PCB status
This is a learning-project submission, not a fabrication-ready PCB. The current PCB layout still needs complete routing, a single clean board outline, design-rule checking, and Gerber/drill verification. See `PCB_STATUS.md` before considering fabrication.

## Files
- `LED_Blinking_Circuit.kicad_pro` — KiCad project settings
- `LED_Blinking_Circuit.kicad_sch` — schematic
- `LED_Blinking_Circuit.kicad_pcb` — PCB layout
- `BOM.csv` — bill of materials
- `PROJECT_REPORT.pdf` — project report
- `PCB_STATUS.md` — current completion status and remaining checks
