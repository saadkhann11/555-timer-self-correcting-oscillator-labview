# LabVIEW Files

Place the main LabVIEW VI and project files in this folder.

Suggested names:

```text
Self_Correcting_555_Oscillator.vi
Self_Correcting_555_Oscillator.lvproj
```

## Expected VI Behavior

The VI should:

1. Create one AO task for `Dev*/ao0:1`.
2. Create one AI task for `Dev*/ai0`.
3. Start both tasks before the loop.
4. Inside the loop:
   - Calculate `V3 = V2 − Setpoint`.
   - Write `[V2, V3]` to AO0 and AO1.
   - Read AI0.
   - Display AI0, V3, error, and history graph.
5. On stop:
   - Write `[0, 0]` to AO outputs.
   - Stop and clear DAQmx tasks.

## Included Reference Screenshot

A reference front panel screenshot is included at:

```text
assets/reference/labview_front_panel_reference.png
```

Add your final LabVIEW block diagram screenshot in this folder if needed.
