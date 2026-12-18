# Sorting Numbers Using Two LIFOs and a Shared RAM

Digital sorting system designed in **Logisim Evolution**. The system sorts a sequence of **4-bit unsigned numbers in ascending order** using two LIFO stacks implemented in a **shared RAM**, a comparator, an address generator, and a microprogrammed control unit.

## Project Information

- **Author:** FERRAH Mohamed Amine
- 
## Overview

This project implements a hardware-based sorting system. Input numbers are stored in a ROM, transferred through a datapath, compared using an unsigned comparator, and sorted using two LIFO stacks stored in one shared RAM. The final sorted sequence is displayed in hexadecimal format.

## Features

- ROM: `16 × 5` memory storing 4-bit input numbers and an `END` bit
- RAM: `16 × 4` shared memory used for two LIFO stacks
- Registers: `X` for current input, `T` for RAM read data, and `Display` for output
- Unsigned comparator for comparing `X` with the top of LIFO1
- Microprogrammed control unit using a state register and microcode ROM
- Address generator for LIFO1/LIFO2 memory management
- Hexadecimal display output
- Modular Logisim circuits: `main`, `ControlUnit`, `AddrGen`

## Repository Structure

```text
.
├── README.md
├── sorting_system.circ        # Logisim Evolution project file
├── docs/
     └── mini_project_report.pdf
