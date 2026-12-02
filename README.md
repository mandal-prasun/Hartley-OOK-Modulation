# Hartley Oscillator-Based On-Off Keying (OOK) Modulation Circuit

## Overview

This project demonstrates the simulation of an **On-Off Keying (OOK) modulation circuit** using **LTspice**.

A Hartley oscillator is used to generate a carrier signal with a target frequency of **1 MHz**. A separate oscillator generates the message signal. The two sections are combined with a transistor-based switching stage to produce an OOK-modulated output.

In OOK, the carrier is switched ON and OFF according to the message signal. It is a form of Amplitude Shift Keying (ASK) in which the presence or absence of the carrier represents the digital signal states.

## Project Objectives

- Generate a 1 MHz carrier signal using a Hartley oscillator.
- Generate a separate message signal using an oscillator circuit.
- Implement OOK modulation using a switching stage.
- Simulate the circuit and inspect its time-domain behaviour in LTspice.

## Circuit Description

The simulated circuit is divided into three functional sections:

1. **Carrier generation:** The Hartley oscillator generates the RF carrier signal. Its resonant network uses inductors and a capacitor.
2. **Message generation:** A separate oscillator provides the message signal that controls the switching operation.
3. **OOK modulation:** A transistor-based switching stage controls whether the carrier appears at the output, producing the OOK signal.

## Simulation

The circuit was designed and simulated in **LTspice** using a transient analysis directive.

The schematic and simulation output can be added to this repository so that the circuit configuration and resulting waveforms can be reviewed.

## Tools Used

- LTspice
- Analog and transistor circuit simulation
- Transient analysis

## Repository Contents

Suggested repository structure:

```text
.
├── README.md
├── OOK_Modulation.asc          # LTspice schematic
├── images/
│   ├── circuit-schematic.png   # Screenshot of the complete schematic
│   └── simulation-output.png   # Screenshot of the simulated output waveform
```

Update the schematic filename and image filenames above if your uploaded files use different names.

## How to Open the Project

1. Install LTspice.
2. Clone or download this repository.
3. Open the `.asc` schematic file in LTspice.
4. Run the transient simulation.
5. Select the relevant circuit nodes to inspect the carrier, message and output waveforms.

## Key Concepts Demonstrated

- Hartley oscillator
- LC resonant circuit
- Oscillator-based signal generation
- Transistor switching
- On-Off Keying (OOK)
- Amplitude Shift Keying (ASK)
- Transient circuit simulation

## Scope and Limitations

This project is a circuit-level simulation. It demonstrates the generation and switching of signals for OOK modulation; it does not represent a complete RF transmitter or a hardware-tested communication system.

The exact message frequency, component tolerances, output power and real-world transmission performance are not specified here.

## Author

**Prasun Bikash Mandal**

Electronics and Communication Engineering
