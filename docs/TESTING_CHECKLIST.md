# Testing Checklist

Use this checklist before uploading results or demonstrating the project.

## Pre-Power Checks

- [ ] Confirm 555 timer orientation and pin numbering.
- [ ] Confirm TLC272 orientation and pin numbering.
- [ ] Confirm all resistor values with a multimeter.
- [ ] Confirm R4, R5, R6, and R7 are all 56 kΩ.
- [ ] Confirm R2 and R3 are 100 kΩ.
- [ ] Confirm C1 is 0.1 µF.
- [ ] Confirm DAQ ground and circuit ground are connected.
- [ ] Confirm +5 V and ground are not shorted.

## LabVIEW / DAQ Checks

- [ ] AO physical channel is set as `Dev*/ao0:1`.
- [ ] AI physical channel is set as `Dev*/ai0`.
- [ ] Only one AO task is used for both AO0 and AO1.
- [ ] AO0 writes V2.
- [ ] AO1 writes V3.
- [ ] AI0 reads the TLC272 output.
- [ ] Stop button safely stops the loop.
- [ ] After stopping, AO outputs are reset to `[0, 0]`.

## Difference Amplifier Test

- [ ] Disconnect the 555 pin 5 connection temporarily.
- [ ] Set V2 = 4 V.
- [ ] Set setpoint = 2 V.
- [ ] Confirm V3 = 2 V.
- [ ] Confirm AI0 reads close to 2 V.
- [ ] Try V2 = 5 V and setpoint = 3 V.
- [ ] Confirm AI0 reads close to 3 V.

## 555 Oscillator Test

- [ ] Connect TLC272 output to 555 pin 5.
- [ ] Power the 555 timer circuit with +5 V.
- [ ] Check pin 3 output using speaker or oscilloscope.
- [ ] Change V2 slowly.
- [ ] Confirm AI0 remains near the setpoint.
- [ ] Confirm output frequency/pitch is more stable.

## Optional Capacitor Test

- [ ] Add 10 µF capacitor between TLC272 pin 3 and GND.
- [ ] Observe slower response in AI0 graph.
- [ ] Confirm output is smoother and less noisy.

## Troubleshooting Test

- [ ] If DAQmx Error -50103 appears, close NI MAX test panels and other running VIs.
- [ ] Reset the NI USB-6001 in NI MAX.
- [ ] Confirm no duplicate AO tasks exist.
- [ ] Confirm the LabVIEW VI clears tasks when stopped.
