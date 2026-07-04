# Hardware Connections

## NI USB-6001 Connections

| DAQ Terminal | Circuit Connection | Purpose |
|---|---|---|
| AO0 | V2 input of difference amplifier | Input/disturbance voltage |
| AO1 | V3 input of difference amplifier | Correction voltage |
| AI0 | TLC272 output / 555 pin 5 | Monitor actual control voltage |
| GND / AGND | Circuit ground | Common reference |

## TLC272 Difference Amplifier Connections

| TLC272 Pin | Connection |
|---:|---|
| 1 | Output `Vo`; connect to 555 pin 5 and DAQ AI0 |
| 2 | Inverting input network using R5 and R4 |
| 3 | Non-inverting input network using R7 and R6 |
| 4 | Ground |
| 8 | +5 V |

## 555 Timer Connections

| 555 Pin | Connection |
|---:|---|
| 1 | Ground |
| 2 | Connected to pin 6 and C1 timing node |
| 3 | Output to R1 and speaker/load |
| 4 | +5 V |
| 5 | Control voltage from TLC272 output |
| 6 | Connected to pin 2 and C1 timing node |
| 7 | Between R2 and R3 |
| 8 | +5 V |

## Component Values

| Component | Value |
|---|---:|
| R1 | 56 Ω |
| R2 | 100 kΩ |
| R3 | 100 kΩ |
| R4 | 56 kΩ |
| R5 | 56 kΩ |
| R6 | 56 kΩ |
| R7 | 56 kΩ |
| C1 | 0.1 µF |
| Optional capacitor | 10 µF between TLC272 pin 3 and GND |
| Speaker | 8 Ω |
| Supply | +5 V |

## Grounding Rule

The DAQ ground, 555 ground, op-amp ground, and power supply ground must all be connected together. Without common ground, LabVIEW readings and analog outputs will not have the same voltage reference.

## Recommended First Test

Before connecting the 555 timer stage:

1. Connect AO0 to V2.
2. Connect AO1 to V3.
3. Connect TLC272 output to AI0.
4. Set `V2 = 4 V` and `Setpoint = 2 V`.
5. LabVIEW should output `V3 = 2 V`.
6. AI0 should read close to `2 V`.
