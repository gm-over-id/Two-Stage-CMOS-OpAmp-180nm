# 02 - DC Analysis

This folder contains the DC operating point (`.op`) and DC sweep simulation results for the **180 nm Two-Stage CMOS Op-Amp** to verify proper biasing and saturation-region operation of all transistors.

## Contents
* **Testbench (`.asc`):** LTspice schematic configured for DC operating point and DC transfer/sweep analysis.
* **Simulation Plots & Tables (`.png`):** Node voltages, branch currents, DC transfer characteristics, and ICMR verification plots.

## Objectives Verified
* All MOSFETs operating firmly in the **saturation region** ($V_{DS} > V_{GS} - V_{th}$).
* Verification of tail current, stage-1 and stage-2 bias currents, and quiescent output voltage.
* Evaluation of **Input Common-Mode Range (ICMR)** and **Output Voltage Swing**.
* Calculation of total **quiescent DC power dissipation** ($P_{DC} = V_{DD} \cdot I_{total}$).

## Key DC Results
* **Supply Voltage ($V_{DD}$):** `1.8 V`
* **Total Bias Current ($I_{total}$):** `[Value] µA`
* **Quiescent Power Dissipation ($P_{DC}$):** `[Value] mW`
* **Output Swing:** `[Min] V to [Max] V`

## Result Preview
![DC Analysis Plot](./dc_plot.png)
