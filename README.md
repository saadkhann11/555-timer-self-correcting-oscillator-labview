# 555 Timer Self-Correcting Oscillator with LabVIEW

A beginner-friendly engineering project that demonstrates a **self-correcting 555 timer oscillator** controlled by **LabVIEW**, an **NI USB-6001 DAQ**, and a **TLC272 difference amplifier**.

The goal is to keep the 555 timer control voltage at a selected reference/setpoint even when the input voltage `V2` changes. LabVIEW calculates and outputs a correction voltage `V3`, then monitors the op-amp output through analog input `AI0`.

## Repository Information

**Recommended repository name:** `555-timer-self-correcting-oscillator-labview`

**GitHub description:** LabVIEW-controlled self-correcting 555 timer oscillator using an NI USB-6001 DAQ, TLC272 difference amplifier, and feedback monitoring to keep the 555 control voltage stable.

## Features

- LabVIEW-controlled 555 timer voltage-controlled oscillator experiment.
- NI USB-6001 analog outputs generate `V2` and `V3`.
- NI USB-6001 analog input monitors the op-amp output / 555 control voltage.
- TLC272 difference amplifier produces `Vo = V2 − V3`.
- Front panel controls for setpoint and input voltage.
- Error display: `Error = Setpoint − AI0 measured voltage`.
- Clean GitHub-ready documentation and engineering diagrams.

## Components Used

| Component | Value / Part | Purpose |
|---|---:|---|
| 555 timer IC | NE555 / compatible | Astable oscillator / voltage-controlled oscillator stage |
| Op-amp | TLC272 / TLC272CD | Difference amplifier |
| DAQ | NI USB-6001 | LabVIEW analog input and output interface |
| R1 | 56 Ω | Speaker/output current limiting |
| R2 | 100 kΩ | 555 timing resistor / potentiometer |
| R3 | 100 kΩ | 555 timing resistor |
| R4, R5, R6, R7 | 56 kΩ each | Difference amplifier resistors |
| C1 | 0.1 µF | 555 timing capacitor |
| Optional capacitor | 10 µF | Smooths TLC272 non-inverting input/control voltage |
| Speaker | 8 Ω | Audible output load |
| Supply | +5 V DC | Powers the 555 and TLC272 |

## Circuit Overview

This project has two main circuit sections:

1. **Difference amplifier stage**  
   LabVIEW outputs `V2` and `V3` using two analog output channels. The TLC272 difference amplifier generates:

   ```text
   Vo = V2 − V3
   ```

2. **555 timer oscillator stage**  
   The op-amp output `Vo` is connected to **pin 5** of the 555 timer. Pin 5 is the control voltage input. By keeping this voltage near the selected setpoint, the oscillator frequency remains more stable when `V2` changes.

## Working Principle

The required correction voltage is calculated by LabVIEW:

```text
V3 = V2 − Setpoint
```

Since the amplifier output is:

```text
Vo = V2 − V3
```

Substituting `V3`:

```text
Vo = V2 − (V2 − Setpoint)
Vo = Setpoint
```

So the 555 timer control voltage should remain close to the selected setpoint.

## Pinout Table

### 555 Timer IC

| Pin | Name | Connection in This Project |
|---:|---|---|
| 1 | GND | Ground |
| 2 | TRIG | Connected with pin 6 and timing capacitor |
| 3 | OUT | Speaker/output load through R1 |
| 4 | RESET | +5 V |
| 5 | CTRL | TLC272 output / DAQ AI0 monitor point |
| 6 | THRESH | Connected with pin 2 and timing capacitor |
| 7 | DISCH | Between R2 and R3 timing network |
| 8 | VCC | +5 V |

### TLC272 Op-Amp

| Pin | Function | Connection |
|---:|---|---|
| 1 | Output | To 555 pin 5 and DAQ AI0 |
| 2 | Inverting input | R5/R4 network |
| 3 | Non-inverting input | R7/R6 network and optional 10 µF capacitor to ground |
| 4 | GND | Circuit ground |
| 8 | VCC | +5 V |

## Circuit Diagram Section

| Diagram | File |
|---|---|
| 555 timer pinout | [`assets/555_timer_pinout.svg`](assets/555_timer_pinout.svg) |
| Difference amplifier | [`assets/difference_amplifier_diagram.svg`](assets/difference_amplifier_diagram.svg) |
| Full circuit connection | [`assets/full_circuit_connection_diagram.svg`](assets/full_circuit_connection_diagram.svg) |
| Breadboard/block wiring | [`assets/breadboard_block_wiring_diagram.svg`](assets/breadboard_block_wiring_diagram.svg) |
| Output waveform behavior | [`assets/output_waveform_diagram.svg`](assets/output_waveform_diagram.svg) |
| 555 timing/capacitor connections | [`assets/timing_and_capacitor_diagram.svg`](assets/timing_and_capacitor_diagram.svg) |
| LabVIEW control dataflow | [`assets/labview_dataflow_diagram.svg`](assets/labview_dataflow_diagram.svg) |

## Calculation / Formula Section

### Main control formula

```text
V3 = V2 − Setpoint
Vo = V2 − V3
```

### Correction voltage table

| Setpoint | V2 = 1 V | V2 = 2 V | V2 = 3 V | V2 = 4 V | V2 = 5 V |
|---:|---:|---:|---:|---:|---:|
| 1 V | 0 V | 1 V | 2 V | 3 V | 4 V |
| 2 V | -1 V | 0 V | 1 V | 2 V | 3 V |
| 3 V | -2 V | -1 V | 0 V | 1 V | 2 V |
| 4 V | -3 V | -2 V | -1 V | 0 V | 1 V |
| 5 V | -4 V | -3 V | -2 V | -1 V | 0 V |


> Important: Some DAQ analog outputs cannot generate negative voltage. If your NI USB-6001 AO range is limited to 0–5 V, only test combinations where `V3` is within the supported output range, or modify the circuit to support negative correction voltage.

### Optional 10 µF capacitor effect

A 10 µF capacitor between TLC272 **pin 3** and **pin 4/GND** creates a low-pass smoothing effect. It reduces noise and slows sudden changes in the control voltage.

Approximate resistance seen at pin 3:

```text
R ≈ R6 || R7 = 56 kΩ || 56 kΩ = 28 kΩ
```

Time constant:

```text
τ = R × C = 28 kΩ × 10 µF ≈ 0.28 s
```

## How to Build / Test

1. Build the TLC272 difference amplifier first.
2. Connect NI USB-6001 AO0 to `V2`.
3. Connect NI USB-6001 AO1 to `V3`.
4. Connect TLC272 output to DAQ AI0.
5. Connect all grounds together.
6. Run the LabVIEW VI.
7. Enter `V2` and `Setpoint`.
8. Confirm that LabVIEW calculates `V3 = V2 − Setpoint`.
9. Confirm that AI0 reads close to the setpoint.
10. After verifying the amplifier, connect TLC272 output to 555 pin 5.
11. Observe the 555 output using the speaker, oscilloscope, or DAQ measurement.

## Suggested Folder Structure

```text
555-timer-self-correcting-oscillator-labview/
├── README.md
├── LICENSE
├── .gitignore
├── data/
│   └── correction_voltage_table.csv
├── docs/
│   ├── PROJECT_DOCUMENTATION.md
│   ├── HARDWARE_CONNECTIONS.md
│   ├── CIRCUIT_WORKING.md
│   ├── CALCULATIONS.md
│   ├── TESTING_CHECKLIST.md
│   ├── GITHUB_UPLOAD_GUIDE.md
│   └── source_correction_voltage_table.docx
├── assets/
│   ├── 555_timer_pinout.svg
│   ├── difference_amplifier_diagram.svg
│   ├── full_circuit_connection_diagram.svg
│   ├── breadboard_block_wiring_diagram.svg
│   ├── output_waveform_diagram.svg
│   ├── timing_and_capacitor_diagram.svg
│   ├── labview_dataflow_diagram.svg
│   └── reference/
│       ├── project_lab_sheet_reference.jpeg
│       └── labview_front_panel_reference.png
└── labview/
    └── README.md
```

## Troubleshooting

| Problem | Possible Cause | Fix |
|---|---|---|
| DAQmx Error -50103 | Resource already reserved | Close NI MAX test panels, stop other VIs, reset device, use one AO task for AO0:1 |
| AI0 reading is wrong | Missing common ground | Connect DAQ GND, op-amp GND, and 555 GND together |
| Output does not equal setpoint | Wrong resistor values or wiring | Verify R4 = R5 = R6 = R7 = 56 kΩ |
| V3 becomes negative | DAQ cannot output negative voltage | Test only valid rows or add level-shifting/bipolar output hardware |
| Frequency changes too much | Pin 5 control voltage unstable | Verify AI0 reading and optional 10 µF capacitor |
| Op-amp output saturates | Output too close to supply rails | Keep setpoint in practical range, about 1.5–5 V |
| No sound from speaker | 555 not oscillating or speaker wiring wrong | Check pins 2, 6, 7, R2, R3, C1, and pin 3 output |

## License

This project is released under the MIT License. See [`LICENSE`](LICENSE) for details.
