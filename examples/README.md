# STM32 Examples

This directory is reserved for verified STM32CubeIDE example projects.

## Required structure for each example
```
Mxx-example-name/
├── README.md
├── Core/
├── Drivers/
├── .project
└── .cproject
```

Each example README should state:
- MCU part number and board revision
- STM32CubeIDE and STM32Cube firmware package versions
- Clock configuration
- Pin mapping and wiring
- Build and flash procedure
- Expected behavior and test evidence
- Known limitations

**Important:** Do not add placeholder pin assignments as if they were verified hardware facts. Commit an example only after it builds and has been tested on the target hardware.
