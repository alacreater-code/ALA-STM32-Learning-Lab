# ALA STM32 Learning Lab

**ALA STM32 Learning Lab** is a learning and portfolio website for practical STM32 embedded-systems education.

## Project goals
- Organize STM32 learning into a progressive 12-module curriculum.
- Connect theory, guided procedure, examples, exercises and evidence of practical work.
- Give learners a simple portfolio structure to document code, tests and debugging.
- Keep the technical baseline explicit: MCU, board, pin mapping, clock configuration and tool versions must be verified for each lab.

## Curriculum
| ID | Module | Area |
|---|---|---|
| M01 | Introduction to STM32 | Foundation |
| M02 | Development Environment | Foundation |
| M03 | GPIO – Digital I/O | Foundation |
| M04 | EXTI – External Interrupt | Foundation |
| M05 | Timer – Base & Input Capture | Control |
| M06 | UART – Serial Communication | Communication |
| M07 | ADC – Analog to Digital | Control |
| M08 | PWM – Pulse Width Modulation | Control |
| M09 | I2C | Communication |
| M10 | SPI | Communication |
| M11 | Encoder – Position & Speed | Control |
| M12 | Integrated Project | Integration |

Each module contains learning objectives, procedure, example, Basic/Practice/Advanced exercises and submission checklist.

## Technical baseline
- Target family for initial development: STM32; the exact MCU/board must be stated per lab.
- IDE and firmware workflow: STM32CubeIDE, STM32CubeMX and STM32 HAL.
- Do not assume pin mappings, clock values, peripheral instances or HAL behavior without checking the selected MCU datasheet, reference manual, board schematic and installed firmware package.
- Examples in this prototype are instructional notes, not certified build-ready firmware.

## Repository structure
```
ALA-STM32-Learning-Lab/
├── index.html
├── assets/
│   ├── css/style.css
│   └── js/app.js
├── docs/
│   └── ROADMAP.md
├── examples/README.md
├── exercises/README.md
└── student-portfolio/README.md
```

## Run locally
Open `index.html` in a modern browser. No build tools or package installation are required for this static prototype.

## GitHub Pages
Repository Settings → Pages → Deploy from a branch → select `main` and `/(root)`.

## Current status
Prototype v0.1. Static front-end only. No authentication, cloud database, online submissions or instructor dashboard yet. Learner profile fields are stored only in the current browser's localStorage.

## Quality gate before publishing labs
1. Confirm MCU and board revision.
2. Confirm pin mapping and electrical limits.
3. Confirm clock tree and peripheral configuration.
4. Build in the stated STM32CubeIDE/toolchain version.
5. Test on real hardware and record expected results and known limitations.
