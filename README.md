# COAL_Project_25L-0699_25L-0522
# Dr. Driving Lite (16-Bit x86 Assembly)

A first-person 3D-perspective driving and parking game built entirely in 16-bit x86 real-mode assembly using VGA Mode 13h (`320x200`, 256 colors). Developed as a Computer Organization and Assembly Language (COAL) project at **FAST-NUCES**.

---

## Authors

* **Abdul Moiz** (`25L-0522`)
* **Saifullah Ijaz** (`25L-0699`)

---

## Features

* **Two Distinct Game Modes:**
* **Level 1 — Highway Mode:** Dodge multi-lane traffic across a 1000-meter stretch before fuel or time runs out.
* **Level 2 — Parking Mode:** Navigate past traffic cones and parked vehicles into a designated bay with an active **8-segment ultrasonic proximity sensor**.


* **Pseudo-3D Perspective Engine:** Custom scanline road projection with dynamic horizon scaling, lane shifting, and depth-scaled sprites (traffic cars, cones, parking bay markings).
* **Cockpit & Live HUD:**
* First-person hood, dashboard, and steering wheel rendering.
* Real-time digital speedometer (`km/h`), distance odometer, score counter, fuel bar (`E` to `F`), and vertical countdown timer bar.


* **Flicker-Free Double Buffering:** Renders frames to an off-screen memory segment (`bufseg`) and synchronizes blits to `0xA000` with the VGA vertical retrace (`port 0x3DA`), preserving crisp BIOS ROM bitmap text via a dedicated text buffer (`textseg`).
* **Custom Hardware Interrupts:** Hooks both the system timer (`INT 08h`) for fixed-timestep physics ticks and the keyboard controller (`INT 09h`) for simultaneous multi-key input handling.

---

## Controls

### Menu Navigation

| Key | Action |
| --- | --- |
| **Up / Down Arrows** | Highlight level option |
| **Enter** | Start selected level |
| **1** | Launch **Highway Mode** directly |
| **2** | Launch **Parking Mode** directly |
| **ESC** | Exit to DOS |

### Gameplay

| Key | Action |
| --- | --- |
| **Up Arrow** (Hold) | Accelerate (up to `120 km/h` on Highway; `25 km/h` in Parking) |
| **Spacebar** (Hold) | Brake |
| **Down Arrow** (Hold) | Reverse (when stopped at `0 km/h`) |
| **Left / Right Arrows** | Steer between lanes |
| **ESC** | Return to main menu |

---

## Requirements & Setup

To assemble and run the game, you need **NASM** (Netwide Assembler) and **DOSBox**.

### Build & Run

1. Save the source code as `game.asm`.
2. Assemble into a flat `.COM` executable:
```bash
nasm -f bin game.asm -o game.com

```


3. Mount the project directory in **DOSBox** and run:
```dos
mount c /path/to/your/folder
c:
game.com

```


*(Tip: Set DOSBox CPU cycles to `max` or `~20000–30000` for optimal frame pacing.)*

---

## Architecture Overview

* **Graphics Pipeline (`INT 10h`, Mode `13h`):**
* **Off-Screen Frame Buffer (`CS + 1000h`):** All geometry—sky, ground, perspective road scanlines, dashed lane dividers, scaled vehicles, and cockpit elements—is drawn off-screen before copying 32,000 words (`64 KB`) to video memory during VSync.
* **Text Layer (`CS + 2000h`):** Static HUD labels are rendered once via BIOS `INT 10h / AH=13h`, captured into `textseg`, and composited over each frame, while dynamic digits (`SCORE`, `DIST`, `km/h`) are plotted directly from the BIOS `8x8` ROM font (`INT 10h / AH=11h, BH=03h`).


* **Physics & Collision Loop:**
* Driven by `timerISR` (`~18.2 Hz` PIT tick).
* **Highway:** Tracks distance accumulation (`distacc`), fuel consumption, traffic recycling via a deterministic lane pattern (`lanepat`), and collision penalties (`-50` points, red sky flash, and a 27-tick cooldown).
* **Parking:** Enforces speed-and-position thresholds (`ppos` between `46` and `59` at `0 km/h` in lane `3` to park cleanly for `+100` points) while dynamically updating the overhead proximity `SENSOR` bar.
