# 2 Way Traffic Light Controller (VLSI Design)

A traffic light controller designed and simulated in **DSCH**, with pedestrian signals, state indicators, a car sensor, emergency handling, night mode, and a hex countdown display.

## Features

- **Walk lights:** pedestrian signals for crossing phases
- **State LEDs:** an indicator LED for each traffic state
- **Car sensor:** an input that reacts to vehicle presence
- **Emergency mode:** an override for emergency situations
- **Night mode:** a low-traffic mode for night-time operation
- **Hex countdown display:** a timer that shows the remaining time in each state

## Tools Used

- DSCH (logic design and simulation)
- [Add others, e.g. Microwind, if you used them]

## Project Structure

```
├── design/        # DSCH schematic files (.sch)
├── report/        # Project report (PDF)
└── README.md
```

## How to Run

1. Install DSCH (part of the Microwind/DSCH suite).
2. Open the main schematic file `[filename].sch` from the `design/` folder.
3. Click **Simulate → Start Simulation**.
4. Toggle the inputs (car sensor, emergency, night mode) to observe the behavior.

## Inputs and Outputs

| Type   | Signal                | Description                           |
|--------|-----------------------|---------------------------------------|
| Input  | Clock                 | Drives the state transitions          |
| Input  | Car sensor            | Detects vehicle presence              |
| Input  | Emergency             | Activates emergency override          |
| Input  | Night mode            | Switches to night operation           |
| Output | Traffic and walk LEDs | Show the current signal state         |
| Output | Hex display           | Shows the countdown timer             |

*(Edit this table to match your actual signal names.)*

## Report

The full project report, covering the design approach, logic, simulation, and results, is in the `report/` folder.

## Contributors

- Malak Patel (24ec466)
- Aneek Sinha (24ec469)

## License

This project was created for academic purposes. [Add a license if you want, e.g. MIT.]
