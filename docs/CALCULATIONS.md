# Calculations

## Difference Amplifier Formula

For a balanced difference amplifier where all four resistors are equal:

```text
R4 = R5 = R6 = R7 = 56 kΩ
```

The output is:

```text
Vo = V2 − V3
```

## Correction Voltage Formula

The goal is:

```text
Vo = Setpoint
```

Since:

```text
Vo = V2 − V3
```

Rearranging:

```text
V3 = V2 − Setpoint
```

## Example

If:

```text
V2 = 4 V
Setpoint = 2 V
```

Then:

```text
V3 = 4 − 2 = 2 V
Vo = 4 − 2 = 2 V
```

So the measured AI0 value should be close to 2 V.

## Correction Voltage Table

| Setpoint | V2 = 1 V | V2 = 2 V | V2 = 3 V | V2 = 4 V | V2 = 5 V |
|---:|---:|---:|---:|---:|---:|
| 1 V | 0 V | 1 V | 2 V | 3 V | 4 V |
| 2 V | -1 V | 0 V | 1 V | 2 V | 3 V |
| 3 V | -2 V | -1 V | 0 V | 1 V | 2 V |
| 4 V | -3 V | -2 V | -1 V | 0 V | 1 V |
| 5 V | -4 V | -3 V | -2 V | -1 V | 0 V |


## Valid Output Range Note

If the DAQ analog output range is 0–5 V, negative V3 values cannot be generated directly. In that case, only test combinations where:

```text
0 V ≤ V3 ≤ 5 V
```

This means `V2` must be greater than or equal to the selected setpoint.

## 10 µF Capacitor Time Constant

The optional 10 µF capacitor between TLC272 pin 3 and ground forms an approximate RC low-pass filter.

The resistance seen at the node is approximately:

```text
R = R6 || R7
R = 56 kΩ || 56 kΩ
R ≈ 28 kΩ
```

Time constant:

```text
τ = R × C
τ = 28 kΩ × 10 µF
τ ≈ 0.28 s
```

The output will take a short time to settle after a change in V2 or setpoint.

## 555 Astable Frequency Approximation

For a normal 555 astable circuit, the approximate frequency is:

```text
f ≈ 1.44 / ((R2 + 2R3) × C1)
```

Using:

```text
R2 = 100 kΩ
R3 = 100 kΩ
C1 = 0.1 µF
```

```text
f ≈ 1.44 / ((100k + 2×100k) × 0.1µF)
f ≈ 1.44 / (300k × 0.1µF)
f ≈ 48 Hz
```

Because pin 5 is controlled externally, the actual frequency can vary from the simple astable approximation.
