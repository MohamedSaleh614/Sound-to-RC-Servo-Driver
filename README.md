# Sound-to-RC-Servo Driver v2.0

A 2-layer PCB hardware project that drives RC servos in response to audio input using an **ATmega328P** (TQFP-32) and an **LM358** (SOIC-8) analog stage.

## Overview
- **MCU:** ATmega328P (TQFP-32) with external crystal and serial/GPIO header breakout
- **Audio Front-End:** LM358 (SOIC-8) with local decoupling passives and stereo jack input (`T`, `R`, `S` / `GND`)
- **Servo Outputs:** 3-pin headers (`D6`, `D9`) with widened `VDD` power routing
- **Stackup:** 2-layer KiCad PCB with `F.Cu` and `B.Cu` shared `GND` copper pours

## Repository Contents
- KiCad schematic and PCB layout files (`v2.0`)
- 3D renders and footprint references
- Gerber and drill outputs (after final DFM verification)

## Pre-Fabrication Checklist
- [ ] Refill copper zones (`B`) and verify **0 DRC errors** and **0 unconnected items**
- [ ] Attach any remaining missing 3D STEP/WRL models (e.g., audio jack, jumper) and check mechanical clearances
- [ ] Inspect plotted Gerbers (`F.Cu`, `B.Cu`, `F.Mask`, drills) in Gerber Viewer for slivers or tight neck-downs
- [ ] Bench-test with a current-limited supply and verify servo return/decoupling stability
