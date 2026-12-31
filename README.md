# Project 14 — DTMOS Technique for Low-Voltage Analog Circuits

**VLSI Design Laboratory | B.Tech Electronics and Communication Engineering | July–November 2025**

## Overview

A team-based analog VLSI study investigating Dynamic Threshold MOS (DTMOS) techniques for low-voltage analog circuits, with a folded-cascode amplifier and common-mode feedback (CMFB) circuit studied through Cadence Virtuoso simulation. The work covers schematic implementation, transistor sizing, DC and transient analysis, power and delay estimation, PVT (process, voltage and temperature) analysis, and layout documentation.

## Working principle

DTMOS uses dynamic body bias to adjust the threshold voltage of a MOS transistor. Forward body bias can reduce the effective threshold voltage during conduction, improving drive at low supply voltage. The bias must be limited to avoid excessive source/body junction current and leakage. Common-mode feedback stabilizes the average output voltage in a differential amplifier.

The reference paper discusses low-voltage CMFB and a one-bit quantizer. Its reported 0.8 V operation and 12 dB CMRR improvement are **literature results**, not independently established performance metrics from this lab project.

## Tools and methodology

- Cadence Virtuoso: schematic capture, transistor sizing and layout.
- Spectre / Analog Design Environment: DC response, transient response, power, delay and PVT simulation.
- Compare the original circuit and the gate-sized configuration.
- Inspect bias stability, waveform behavior, and process-corner variation.

The lab report lists the technology as `0.45 nm`; the actual process node and PDK could not be verified from the supplied artifacts. No editable design database, PDK, simulator netlist or numerical waveform export was provided.

## Simulation evidence

| Analysis | Without sizing | With gate sizing |
|---|---|---|
| Circuit and simulation evidence | [Original configuration](simulation/withoutsizing.png) | [DC analysis with sizing](simulation/DCanalysiswithgatesizing.png) |
| DC response | [DC response](simulation/DCresponsewithoutsizing.png) | [DC response](simulation/DCanalysiswithgatesizing.png) |
| Transient response | [Output](simulation/output.png) | [Sized output](simulation/output_s_tran__s.png) |
| Power | [Power screenshot](simulation/powerwithoutsizing.png) | [Power screenshot](simulation/powerwithsizing.png) |
| Delay | [Delay screenshot](simulation/delaywithoutsizing.png) | See lab report |
| PVT | [PVT evidence](simulation/pvtwithout.png) | [PVT plot](simulation/pvt_withgatesizing.png), [PVT analysis](simulation/pvtwithgatesizing.png), [PVT table](simulation/pvttablewithsizing.png) |

Additional evidence: [FF transient screenshot](simulation/ff.png), [lab photograph](simulation/cadence-lab-photo.webp). Circuit and layout screenshots are also included on pages 3–7 of the report.

### Cadence DC analysis

![DC analysis with gate sizing](simulation/DCanalysiswithgatesizing.png)

### Transient output with sizing

![Transient response](simulation/output_s_tran__s.png)

### PVT analysis

![PVT analysis](simulation/pvt_withgatesizing.png)

## Reported numerical results

The following are transcribed from the report (page 5); these are not independently reproduced measurements.

| Parameter | Without sizing | With sizing |
|---|---:|---:|
| Power | 6.118 µW | 6.118 µW |
| Delay | 550.0 ps | 550.0 µs (as printed) |
| Power-delay product | 3.36 fJ | 3.36 fJ (as printed) |

**Verification note:** A delay of 550 ps and power of 6.118 µW imply a power-delay product of approximately 3.365 fJ. The sized delay shown in the report has a conflicting unit (µs), and the two power screenshots are identical. Therefore, a sizing-related performance improvement cannot be verified from these files. See the original simulation evidence for context.

## Challenges and design considerations

- Low supply-voltage headroom and transistor biasing.
- Forward body-bias junction current and leakage.
- Maintaining differential gain, output swing and stable output common-mode voltage.
- Process and temperature variation; transistor sizing and PVT analysis.
- Balancing speed, power and output resolution.

## Repository contents

- [Lab report (9 pages)](docs/DTMOS-Lab-Report.pdf) — theory, circuit, sizing, waveform measurements, PVT, layout and conclusions. Student registration numbers were removed for public sharing.
- `simulation/` — all 13 supplied simulation screenshots plus the laboratory photograph. The three BMP screenshots are losslessly converted to PNG for convenient browser viewing.

## Team and academic context

Team project completed by Poola Navya, Raghavi V., Patnam Yasaswini and Gaurang Kishore R. as part of the VLSI Design assignment (23ECE302) and VLSI Design Laboratory (23ECE383), Amrita School of Engineering, Bengaluru.

## Reference

Mohammad Maymandi-Nejad and Manoj Sachdev, “DTMOS Technique for Low-Voltage Analog Circuits,” IEEE Transactions on Very Large Scale Integration (VLSI) Systems, vol. 14, no. 10, October 2006 (as cited in the supplied lab report). The report also lists supporting tutorial references.
