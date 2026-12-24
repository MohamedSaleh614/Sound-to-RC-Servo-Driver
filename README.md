# Sound-to-RC-Servo Driver

2-layer KiCad PCB for driving RC servos from audio input using an **ATmega328P** (TQFP-32) and an **LM358** (SOIC-8).

## Specs
- **MCU:** ATmega328P (TQFP-32) with crystal and serial/GPIO header
- **Audio input:** LM358 stage with 3.5 mm stereo jack (`T`, `R`, `S` / `GND`)
- **Servo headers:** `D6` and `D9` with widened `VDD` traces
- **Board:** 2-layer KiCad layout with `F.Cu` and `B.Cu` shared `GND` pours

## Files
- KiCad schematic and PCB files
- Gerbers and drill files
- 3D renders / notes

## Before Ordering
- Refill zones (`B`), confirm 0 DRC errors, and check Gerbers for slivers or tight clearances.

