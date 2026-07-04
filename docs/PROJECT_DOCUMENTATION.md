# Project Documentation

## Project Title

**555 Timer Self-Correcting Oscillator with LabVIEW**

## Objective

The objective of this project is to create a 555 timer oscillator whose control voltage is automatically corrected using LabVIEW. The system uses an NI USB-6001 DAQ to generate two analog voltages and read the actual control voltage from the circuit.

## System Summary

The project is based on three main parts:

1. **LabVIEW software**
   - User enters `Setpoint` and `V2`.
   - LabVIEW calculates `V3`.
   - LabVIEW writes `V2` and `V3` to analog outputs.
   - LabVIEW reads AI0 to monitor the real circuit output.

2. **TLC272 difference amplifier**
   - Receives `V2` and `V3`.
   - Produces `Vo = V2 − V3`.
   - Sends `Vo` to 555 pin 5.

3. **555 timer oscillator**
   - Operates as an astable oscillator / voltage-controlled oscillator.
   - Pin 5 control voltage affects the oscillation frequency.
   - Speaker/load is driven from pin 3.

## Main Formula

```text
V3 = V2 − Setpoint
Vo = V2 − V3
Vo ≈ Setpoint
```

## Hardware Used

| Item | Value / Part |
|---|---|
| DAQ | NI USB-6001 |
| Software | LabVIEW |
| Timer IC | 555 timer |
| Op-amp | TLC272 / TLC272CD |
| Difference amplifier resistors | 56 kΩ each |
| Timing resistors | R2 = 100 kΩ, R3 = 100 kΩ |
| Timing capacitor | C1 = 0.1 µF |
| Output load | 8 Ω speaker through R1 = 56 Ω |
| Supply | +5 V DC |

## LabVIEW Front Panel

The front panel should include:

- Physical channel selector for AO: `Dev*/ao0:1`
- Physical channel selector for AI: `Dev*/ai0`
- Setpoint numeric control
- V2 input numeric control
- V3 correction indicator
- AI0 measured input indicator
- Error indicator
- AI0 history graph
- Stop button

## LabVIEW Block Diagram Logic

```text
Start AO task and AI task
WHILE Stop button is false:
    Read Setpoint
    Read V2
    V3 = V2 − Setpoint
    Write [V2, V3] to AO0 and AO1
    Read AI0
    Error = Setpoint − AI0
    Display AI0, V3, Error, and graph
END WHILE
Write [0, 0] to analog outputs
Stop and clear DAQmx tasks
```

## Important Safety Notes

- Never connect the full circuit before checking the op-amp output with a multimeter.
- Keep all grounds common.
- Verify the actual voltage range supported by the analog outputs.
- Avoid negative `V3` values unless the hardware supports bipolar output.
- Power off the breadboard while changing wiring.
