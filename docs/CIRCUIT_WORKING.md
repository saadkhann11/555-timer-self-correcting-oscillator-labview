# Circuit Working

## 1. Difference Amplifier Stage

The TLC272 op-amp is configured as a difference amplifier. The four resistors R4, R5, R6, and R7 are all 56 kΩ. Because the resistor ratios are equal, the op-amp output follows:

```text
Vo = V2 − V3
```

Where:

- `V2` is generated from NI USB-6001 AO0.
- `V3` is generated from NI USB-6001 AO1.
- `Vo` is the op-amp output.

## 2. LabVIEW Correction Logic

LabVIEW receives a user-selected setpoint. The setpoint is the desired voltage at the op-amp output and at the 555 timer control pin.

LabVIEW calculates:

```text
V3 = V2 − Setpoint
```

Then the amplifier produces:

```text
Vo = V2 − V3
Vo = Setpoint
```

## 3. 555 Timer Stage

The 555 timer is used as an astable oscillator / voltage-controlled oscillator. Its timing network is built using R2, R3, and C1.

The control voltage on pin 5 changes the internal reference levels of the 555 timer. Because the timing capacitor charges and discharges according to these internal thresholds, changing pin 5 can change the oscillation frequency.

In this project, the goal is to keep pin 5 stable so that the frequency remains more stable when the input voltage changes.

## 4. Optional 10 µF Capacitor

A 10 µF capacitor can be connected between TLC272 pin 3 and ground.

This creates a smoothing effect:

- Reduces noise.
- Slows sudden voltage changes.
- Makes the frequency transition smoother.
- Adds delay to the control response.

## 5. What the User Should Observe

When the project is working correctly:

- Changing V2 should cause LabVIEW to change V3.
- AI0 should stay close to the setpoint.
- The 555 output pitch/frequency should remain more stable than without correction.
