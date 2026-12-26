# Two-Stage CMOS Comparator

A 1 V two stage CMOS comparator designed in Cadence Virtuoso with gpdk090. It covers the schematic, layout, DRC, LVS, RC extraction and Monte Carlo mismatch analysis.

This was my course project for Analog CMOS Integrated Circuits at Nirma University.

## Circuit

![Schematic](images/design/schematic.png)

The first stage is an NMOS differential pair with an active PMOS load. A 20 µA reference is mirrored to make the tail current. The second stage is an inverter that drives a 50 fF load. VINN is held at 700 mV and the output goes high when VINP is above it.

| Device | Function | W / L |
|---|---|---|
| NM0 and NM1 | Input pair | 3 µm / 360 nm |
| PM1 and PM3 | PMOS load | 3.2 µm / 360 nm |
| NM5 and NM2 | Bias mirror and tail | 2.5 µm / 360 nm |
| MPinv | Inverter PMOS | 5 µm / 100 nm |
| MNinv | Inverter NMOS | 120 nm / 100 nm |

I used 360 nm length in the first stage for more gain and better matching. The inverter is sized so that it switches close to the balance voltage of node X which is the output of the first stage. This keeps the systematic offset small.

![Testbench](images/design/testbench.jpeg)

## Results

Measured at 1 V and 27 °C with 50 mV overdrive.

| Parameter | Schematic | Post layout |
|---|---|---|
| Trip point | 700.737 mV | 700.718 mV |
| Systematic offset | 0.737 mV | 0.718 mV |
| Average delay | 1.070 ns | 1.126 ns |
| tpLH | 1.028 ns | 1.088 ns |
| tpHL | 1.111 ns | 1.164 ns |
| Rise time | 573 ps | 598 ps |
| Fall time | 1.021 ns | 1.043 ns |
| Average power | 51.99 µW | 52.10 µW |
| First stage gain | 27.87 dB | 27.86 dB |
| First stage bandwidth | 31.84 MHz | 30.73 MHz |
| First stage unity gain frequency | 1.157 GHz | 1.060 GHz |
| Total gain | 45.52 dB | 45.56 dB |
| Random offset (1σ over 100 runs) | 5.40 mV | 4.84 mV |

### DC and transient

![DC transfer](images/dc/dc_transfer.jpeg)

![Transient](images/transient/transient.jpeg)

The average delay falls from about 4 ns at 2 mV overdrive to about 1 ns at 100 mV.

![Overdrive sweep](images/transient/overdrive_sweep_split.jpeg)

### Temperature

| Temperature | Trip point | Average delay | Power |
|---|---|---|---|
| -40 °C | 701.547 mV | 0.906 ns | 53.46 µW |
| 27 °C | 700.737 mV | 1.070 ns | 51.99 µW |
| 125 °C | 699.616 mV | 1.309 ns | 50.16 µW |

Supply and process corners were not simulated.

### AC response

![AC response](images/ac/ac_bode.jpeg)

The input is biased at 700 mV for the AC values in the table.

## Layout

![Layout](images/layout/layout.jpeg)

The PMOS devices are in an n-well at the top and the NMOS devices are at the bottom. Both have guard rings. The wide devices use multiple fingers so the extracted netlist has 17 transistors instead of 8.

DRC is clean and LVS matches. My first LVS runs failed because of two shorts near the bias mirror and NM0. I fixed them by moving the vias.

![DRC](images/layout/drc_clean.png)

![LVS](images/layout/lvs_match.png)

RC extraction gave 142 resistors and 74 capacitors.

![RCX log](images/layout/rcx_log.png)

## Post layout simulation

The extra wiring capacitance at node X increases the delay by 5.3% and lowers the unity gain frequency by 8.4%. The gain, power and trip point hardly change.

![Transient before and after extraction](images/post_layout/transient_schematic_vs_extracted.png)

![AC before and after extraction](images/post_layout/ac_schematic_vs_extracted.png)

## Monte Carlo

The random offset has a standard deviation of 5.4 mV over 100 runs. This is about 7 times the systematic offset of 0.74 mV so device mismatch decides the resolution of this comparator.

![Offset histogram](images/monte_carlo/offset_histogram_schematic.png)

The setup and the extracted run are in [MONTE_CARLO.md](MONTE_CARLO.md).

## OCEAN script

`ocean/comparator_pvt.ocn` runs the DC, transient and AC simulations over temperature, supply and overdrive and writes a CSV file. Before running it copy the `design`, `resultsDir` and `modelFile` lines from ADE L into the top of the script. The VDD source has to be set to `vsup` and VIN to `vin` with pulse levels of `0.7-vod` and `0.7+vod` and an AC magnitude of 1. The results above were taken from ADE L and ADE XL and not from this script.

## Tools

Cadence Virtuoso, Layout XL, ADE L, ADE XL, Spectre and Assura
