# APB-Based-SPI-Master-IP-Core
Design and Implementation of an APB-Based SPI Master IP Core using Verilog HDL
# APB-Based SPI Master IP Core

<div align="center">

**RTL Design | Digital Design | Front-End VLSI**

![Verilog](https://img.shields.io/badge/HDL-Verilog-blue)
![Protocol](https://img.shields.io/badge/Interface-AMBA%20APB-green)
![Communication](https://img.shields.io/badge/Protocol-SPI-orange)
![Domain](https://img.shields.io/badge/Domain-VLSI%20Design-purple)

</div>

## Project Overview

The **APB-Based SPI Master IP Core** is a digital hardware design project that integrates an SPI Master interface with an AMBA APB-based register interface.

The design provides a structured approach to configuring and controlling SPI communication through APB register accesses.

## Project Objectives

- Design an SPI Master using Verilog HDL.
- Integrate an APB-based register interface.
- Develop a modular and synthesizable RTL architecture.
- Understand serial communication and control logic.
- Perform RTL simulation and functional verification.

## Key Features

- APB-based register interface.
- SPI Master communication.
- Configurable SPI clock polarity and phase.
- Support for SPI Modes 0, 1, 2 and 3.
- Serial data transmission and reception.
- Slave selection control.
- Programmable clock generation.

## Design Architecture

The project is organized into functional RTL blocks:

- APB Interface
- SPI Controller
- Baud Rate Generator
- Shift Register
- Slave Select Controller

## Technology Stack

| Category | Technology |
|---|---|
| HDL | Verilog |
| Interface | AMBA APB |
| Serial Protocol | SPI |
| Simulation | ModelSim |
| Synthesis | Synopsys Design Compiler |
| RTL Analysis | Synopsys VC SpyGlass |

## Verification

The project includes RTL simulation and testbench-based functional checking.

Verification activities include:

- Reset operation.
- APB read and write transactions.
- SPI data transmission and reception.
- SPI clock mode testing.
- Simulation waveform analysis.

## Repository Structure

```text
APB-Based-SPI-Master-IP-Core/
│
├── rtl/
├── testbench/
├── simulation/
├── docs/
└── README.md
```

*Update this structure to match the actual files in your project.*

## Author

**Pranali Jingonda Nandre**

Electronics & Telecommunication Engineering  
Aspiring VLSI Design Engineer

[GitHub Profile](https://github.com/pranalinandre29-glitch)

**Project Focus:** Front-End VLSI Design | RTL Development | Functional Verification

---

<div align="center">

**Think | Design | Simulate | Verify**

</div>
