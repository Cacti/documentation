# Check calculations and legends

Compare a point-by-point calculation with a summary over time. The CDEF and
VDEF examples use the same three samples so you can check the results by hand.

[Visual guide](Visual-Guide.md) · Cacti 1.2.32 maintenance · Emerald

- [Choose a series calculation](#choose-a-series-calculation)
- [Convert bytes to bits](#convert-bytes-to-bits)
- [Draw one direction below zero](#draw-one-direction-below-zero)
- [Summarize a time range](#summarize-a-time-range)
- [Find the highest value](#find-the-highest-value)
- [Read an average](#read-an-average)
- [Pick a legend format](#pick-a-legend-format)
- [Read decimal precision](#read-decimal-precision)
- [Check a shared color](#check-a-shared-color)
- [Read a color code](#read-a-color-code)

## Choose a series calculation

A CDEF produces another series. Use it when each point needs the same unit
conversion or calculation.

![Samples 2, 4, 6 → Multiply each by 8 → Results 16, 32, 48][map-cdefs]

![Available CDEF expressions][screen-cdefs]

[Read more about CDEFs][ref-cdefs]

## Convert bytes to bits

Check the order of the source, constant and operator. The conversion changes
the plotted values while keeping the stored series in its original units.

![125 bytes per second → Multiply by 8 → 1,000 bits per second][map-bits]

![Turn Bytes into Bits expression][screen-bits]

[Read more about CDEFs][ref-bits]

## Draw one direction below zero

A mirrored traffic graph can show outbound values below zero. Decide whether
the legend should show the magnitude or the signed result.

![Outbound value 12 → Multiply by negative one → Plot at minus
12][map-negative]

![Make Stack Negative expression][screen-negative]

[Read more about CDEFs][ref-negative]

## Summarize a time range

A VDEF reduces a series to one result over a range. Check the selected time
range before comparing summaries.

![Samples 2, 4, 6 → Maximum 6 and Average 4][map-vdefs]

![Available VDEF definitions][screen-vdefs]

[Read more about VDEFs][ref-vdefs]

## Find the highest value

The maximum is the highest available value in the selected range. A longer
range may use consolidated values and show a different peak.

![Values 8, 14, 11 → MAXIMUM → Peak 14][map-maximum]

![Maximum definition][screen-maximum]

[Read more about VDEFs][ref-maximum]

## Read an average

Compare the mean with the peak over the same interval. This example uses three
known values sampled at equal intervals.

![Values 8, 14, 11 → AVERAGE → Mean 11][map-average]

![Average definition][screen-average]

[Read more about VDEFs][ref-average]

## Pick a legend format

Choose precision to match the measurement. Check that the displayed unit agrees
with any conversion applied before printing.

![Calculated value and Print format → Legend text][map-gprints]

![GPRINT preset list][screen-gprints]

[Read more about GPRINT Presets][ref-gprints]

## Read decimal precision

In the Load Average preset, `.2` specifies two decimal places. Rounding the
number for the legend leaves the stored value unchanged.

![Sample 1.236 → Two decimal places → Display 1.24][map-precision]

![Load Average print format][screen-precision]

[Read more about GPRINT Presets][ref-precision]

## Check a shared color

Review usage before editing a shared color. Check that neighboring series
remain distinguishable in both the plot and its legend.

![Shared color → Graph items and Template items][map-colors]

![Colors, swatches and usage][screen-colors]

[Read more about Colors][ref-colors]

## Read a color code

Read the six hexadecimal digits as pairs for red, green and blue. Keep a text
label for the series so readers can identify it without relying on color.

![Red 00, green 00 → Blue 00 → Black 000000][map-color-value]

![Black color record][screen-color-value]

[Read more about Colors][ref-color-value]

[Next guide · Plan discovery and check results](Visual-Automation.md)

[map-cdefs]: images/guide/cdefs.svg
[screen-cdefs]: images/guide/cdefs.png
[ref-cdefs]: CDEFs.md
[map-bits]: images/guide/bits.svg
[screen-bits]: images/guide/bits.png
[ref-bits]: CDEFs.md
[map-negative]: images/guide/negative.svg
[screen-negative]: images/guide/negative.png
[ref-negative]: CDEFs.md
[map-vdefs]: images/guide/vdefs.svg
[screen-vdefs]: images/guide/vdefs.png
[ref-vdefs]: VDEFs.md
[map-maximum]: images/guide/maximum.svg
[screen-maximum]: images/guide/maximum.png
[ref-maximum]: VDEFs.md
[map-average]: images/guide/average.svg
[screen-average]: images/guide/average.png
[ref-average]: VDEFs.md
[map-gprints]: images/guide/gprints.svg
[screen-gprints]: images/guide/gprints.png
[ref-gprints]: GPRINTs.md
[map-precision]: images/guide/precision.svg
[screen-precision]: images/guide/precision.png
[ref-precision]: GPRINTs.md
[map-colors]: images/guide/colors.svg
[screen-colors]: images/guide/colors.png
[ref-colors]: Colors.md
[map-color-value]: images/guide/color-value.svg
[screen-color-value]: images/guide/color-value.png
[ref-color-value]: Colors.md

---

Copyright (c) 2004-2026 The Cacti Group
