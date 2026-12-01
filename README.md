# kitchen-gas-leak-digital-twin
# Digital Twin: Methane Leak in a Kitchen

> **This is an educational project.** It was created as a university assignment (variant 3) to learn the core ideas of digital twins: synchronization, virtual sensors, prediction and action. All numbers are simplified and conditional, and the model is **not** a real safety system.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/kitchen-gas-leak-digital-twin/blob/main/gas_leak_digital_twin.ipynb)

## Overview

A gas hose on a kitchen stove starts leaking at second 120. Methane is lighter than air, so it collects near the ceiling, while the gas sensor sits lower and gives noisy readings. The digital twin receives only these noisy measurements and has to:

1. clean up the sensor noise,
2. estimate the gas concentration near the ceiling, which nobody measures,
3. judge how dangerous the situation is,
4. predict how much time is left before the alarm threshold,
5. shut off the gas valve and switch on the fan by itself.

| Real kitchen | Digital twin |
| --- | --- |
| Stove, hose, valve, air | Physical model (a differential equation) |
| Methane sensor, temperature sensor, valve state | Kalman filter removes the noise |
| Ceiling concentration is not measured by anyone | **Virtual sensor**: `C_ceiling = 1.5 · C` |
| We do not know when it becomes dangerous | **Prediction**: time until the 20 % LEL threshold |
| A person may not hear the warning | **Action**: close the valve and start the fan |

*LEL = lower explosive limit. Concentrations are given in % of LEL.*

## How it was built

The notebook follows a step-by-step structure and is meant to be run cell by cell.

**1. Parameters.** Time step 1 s, simulation length 1200 s, leak at 120 s, warning threshold 10 % LEL, alarm threshold 20 % LEL. Randomness is fixed with `np.random.default_rng(3)` for reproducible results.

**2. The "real" kitchen** (`RealKitchen` class). Instead of a real room, the process is simulated with the equation

```
dC/dt = 0.05 − 0.001 · C
```

where 0.05 is the leak source (% LEL per second) and 0.001·C is natural ventilation. When the fan is on, the ventilation coefficient increases (a conditional value of 0.01). When the valve is closed, the source disappears. The sensors add Gaussian noise: methane σ = 0.5 % LEL, temperature σ = 0.3 °C, plus the valve state.

**3. The digital twin** (`KitchenTwin` class). It does four things:

- **Synchronization:** a Kalman filter smooths the methane and temperature readings.
- **Virtual sensor:** ceiling concentration `C_ceiling = 1.5 · C` (the coefficient is conditional, because methane accumulates at the top).
- **Risk index (0–100):** built from four signs: ceiling concentration (10 % warning, 20 % alarm), fast growth rate (> 1.5 % LEL per minute), and an open gas valve while gas is present. Levels: 0–29 NORMAL, 30–59 ATTENTION, 60–100 DANGER.
- **Prediction and action:** the twin estimates the leak source from the measurements and calculates the time until the ceiling concentration reaches 20 % LEL. When it does, the twin closes the valve and turns on the fan.

**4. Three scenarios:**

- **A:** no twin, nobody reacts.
- **B:** the twin only warns, but nobody hears it (the physics is the same as in A).
- **C:** the twin acts by itself at 20 % LEL.

**5. Visualization:**

- a dashboard with four plots (methane, ceiling concentration with the virtual sensor, prediction versus real remaining time, risk index),
- an animation of a kitchen cross-section (stove, hose, valve, sensors, gas layer under the ceiling, fan, risk bar),
- a comparison plot of scenarios A and C.

**6. Conclusion.** The notebook generates a 7-sentence summary from the simulation results and includes sample answers to the control questions.

## Results (seed = 3)

| Metric | Value |
| --- | --- |
| "ATTENTION" level reached | 147 s |
| "DANGER" level reached | 292 s |
| Ceiling concentration really reached 20 % LEL | 430 s |
| Time gained by the twin | 138 s (about 2.3 min) |
| Twin closed the valve (scenario C) | 432 s |
| Ceiling maximum, scenario A/B | 49.5 % LEL |
| Ceiling maximum, scenario C | 20.1 % LEL |
| Mean error of the virtual sensor | 0.24 % LEL |

Without the twin the concentration keeps growing toward its steady state. With the twin, the action stops the growth near the alarm threshold, and the fan then brings the concentration back to zero.

## Running the project

**Google Colab (recommended):** click the Colab badge above, or upload `gas_leak_digital_twin.ipynb` via *File → Upload notebook*, then run the cells in order with Shift + Enter. No installation is needed.

**Locally:**

```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook gas_leak_digital_twin.ipynb
```

`gas_leak_digital_twin.py` contains the same code as one script. The animation uses `IPython.display`, so it is shown only in Jupyter or Colab.

## Parameters

All parameters are in the first cell:

| Parameter | Value | Meaning |
| --- | --- | --- |
| `T_END` | 1200 s | simulation length |
| `LEAK_T` | 120 s | leak start |
| `SOURCE` | 0.05 % LEL/s | gas source |
| `K_VENT` | 0.001 1/s | natural ventilation |
| `K_FAN` | 0.01 1/s | fan ventilation (conditional value) |
| `CEIL` | 1.5 | ceiling coefficient (conditional value) |
| `WARN` / `ALARM` | 10 / 20 % LEL | warning and alarm thresholds |

## Ideas to experiment with

- Lower `K_FAN` and see how the concentration falls more slowly.
- Raise `ALARM` to 40 % LEL: does the twin still stop the danger in time?
- Increase the methane sensor noise from 0.5 to 3.0: why does the virtual sensor become jittery?
- Add a new rule: a sound warning when the ceiling concentration exceeds 5 % LEL.

## Disclaimer

This is a learning model. The numbers are approximate and must not be used as real safety norms. Real gas safety systems use certified sensors and follow official standards.
