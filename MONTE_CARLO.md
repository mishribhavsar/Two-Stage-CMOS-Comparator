# Monte Carlo Mismatch Analysis

In the nominal simulation both input transistors are identical so it shows only the systematic offset of 0.737 mV. In a real chip the threshold voltage and current factor change a little from device to device. Monte Carlo repeats the simulation with random values from the gpdk090 mismatch models and gives the spread of the offset.

## Setup

| Setting | Value |
|---|---|
| Variation | Mismatch only |
| Sampling | Random |
| Points | 100 |
| Seed | 12345 |
| Sweep | VINP from 0.66 V to 0.74 V in 100 µV steps |
| Trip point | VINP when OUT crosses 0.5 V |
| Offset | Trip point minus 700 mV |
| Conditions | 1 V, 27 °C, 20 µA bias |

![Monte Carlo settings](images/monte_carlo/monte_carlo_settings.png)

I first tried a sweep from 0.69 V to 0.71 V. It was too narrow for the samples with large offset and gave 12 errors so I made it wider. My first extracted run gave the same values as the schematic because the extracted view was not being used. I fixed it by putting `av_extracted` first in the switch view list.

## Results

| Quantity | Schematic | Extracted |
|---|---|---|
| Standard deviation | 5.40 mV | 4.84 mV |
| Mean offset | 0.44 mV | 0.37 mV |
| Minimum | -11.41 mV | -13.24 mV |
| Maximum | 11.93 mV | 11.85 mV |
| Samples beyond 10 mV | 6 of 100 | 4 of 100 |

![Schematic](images/monte_carlo/offset_histogram_schematic.png)

![Extracted](images/monte_carlo/offset_histogram_extracted.png)

The standard deviation is about 7 times the systematic offset. The resolution is therefore set by device mismatch.

The schematic and extracted values are close to each other. With only 100 samples the standard deviation itself can be off by about 7% so the difference does not mean that the layout improved the matching.

## Limitations

Only device mismatch is included and not process corners. The input pair is not in a common centroid layout so a real chip can have some extra offset from gradients.

The offset can be reduced with a larger input pair and load or with a common centroid layout. The larger area will add capacitance and make the comparator slower.
