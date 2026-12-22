# 01 - Schematic

This folder contains the transistor-level LTspice schematic and supporting files for the **180 nm Two-Stage Miller-Compensated CMOS Operational Amplifier**.

## Contents
* **LTspice Schematic (`.asc`):** Complete transistor-level circuit diagram.
* **Model / Symbol Files (`.lib` / `.txt` / `.asy`):** 180 nm CMOS transistor model parameters (if applicable).
* **Schematic Image (`.png`):** High-resolution snapshot of the circuit schematic.

## Circuit Architecture
* **Input Stage (Stage 1):** Differential amplifier with an active current-mirror load for high differential gain and common-mode rejection.
* **Gain Stage (Stage 2):** Common-source amplifier with an active load providing high output swing and additional voltage gain.
* **Frequency Compensation:** Miller compensation network between Stage 1 and Stage 2 to ensure closed-loop stability and adequate phase margin.
* **Biasing Network:** Current mirror biasing circuit establishing the required tail and stage currents.

## Schematic Preview
![Two-Stage CMOS Op-Amp Schematic](./schematic.png)
