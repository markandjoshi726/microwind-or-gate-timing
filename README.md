# Two-input OR gate timing in Microwind

**Markand Joshi** · VLSI Design · Nirma University · 120 nm

The design goal was a 2 ns average propagation delay. The loaded simulation came within **13.5 ps** of that target, but the waveform also shows incomplete transitions. That makes the shape of the output as important as the average delay.

## Timing comparison

| Simulation condition | High to low | Low to high | Mean delay |
| --- | ---: | ---: | ---: |
| No added capacitor | 18 ps | 9 ps | 13.5 ps |
| Approximately 1 pF added, slower input clocks | 2,017 ps | 1,956 ps | 1,986.5 ps |

The mean is the arithmetic average of the two transition delays selected in the report. For the loaded case, (2,017 + 1,956) / 2 = 1,986.5 ps, or **1.9865 ns**. Individual transitions vary, as shown in the traces. [View the timing data](timing.csv).

| Baseline · 10 ns view | Loaded · 200 ns view |
| --- | --- |
| [![Square output pulses without an added capacitor](figures/baseline.jpg)](figures/baseline.jpg) | [![Rounded transitions and shallow dips with the added load](figures/loaded.jpg)](figures/loaded.jpg) |

The white and green traces show inputs A and B. The red trace shows output F. In the loaded run, some short low pulses end before F reaches the lower rail. The input clocks also changed, so the two runs cannot isolate the effect of capacitance alone.

## Why the first stage looks like NOR

![Microwind layout with two parallel NMOS paths on the left and an inverter on the right](figures/layout.jpg)

The two NMOS transistors on the left share a pull-down path to ground through parallel branches. Either high input pulls the intermediate node low. The PMOS load pulls that node high when both inputs are low. This gives the intermediate node the NOR function. The inverter on the right restores the intended OR polarity at F.

| A | B | Intermediate NOR | Final OR |
| --- | --- | --- | --- |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 |

## Source and limits

The layout and baseline waveform come from page 5 of my course report, *2 Input OR Gate*. Pages 6 to 8 document the load, input settings, second waveform and delay calculations. The waveform title bars were cropped for privacy.

This archive preserves reported simulation results. The editable Microwind layout and raw simulation data were unavailable, so the timing calculations could be checked but the simulations could not be rerun.
