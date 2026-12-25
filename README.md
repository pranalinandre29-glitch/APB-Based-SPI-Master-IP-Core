 <div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&pause=1000&color=00D9FF&center=true&vCenter=true&width=650&lines=APB-Based+SPI+Master+IP+Core;RTL+Design+using+Verilog+HDL;AMBA+3+APB+and+SPI+Protocol" alt="Animated Project Title"/>

# APB-Based SPI Master IP Core

**RTL Design | Verilog HDL | AMBA 3 APB | SPI Protocol**

<img src="https://img.shields.io/badge/Language-Verilog%20HDL-blue?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Bus-AMBA%203%20APB-0E7490?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Protocol-SPI-6D28D9?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Simulation-ModelSim-green?style=for-the-badge"/>

</div>

---

## 📌 Project Overview

The **APB-Based SPI Master IP Core** is a Verilog HDL-based design that integrates an SPI Master with an AMBA 3 APB slave interface.

The APB interface provides register-based configuration and control of the SPI Master. The SPI Master performs serial data transmission and reception through MOSI and MISO signals with a programmable serial clock.

The design follows a modular RTL architecture, consisting of separate blocks for APB register access, SPI control, baud-rate generation, data shifting, and slave selection.

## 🎯 Project Objectives

- Design an SPI Master using Verilog HDL.
- Implement an AMBA 3 APB slave interface.
- Develop programmable control and data registers.
- Generate a programmable SPI clock.
- Support all four SPI operating modes.
- Support MSB-first and LSB-first data transmission.
- Develop a modular and synthesizable RTL architecture.
- Verify the design through simulation and waveform analysis.

## 🏗️ Design Architecture

The design consists of five major functional blocks:

1. **APB Slave Interface:** Handles APB register read and write operations.
2. **SPI Master Controller:** Controls SPI communication operations.
3. **Baud Rate Generator:** Generates the programmable SPI clock.
4. **Shift Register Block:** Handles serial data transmission and reception.
5. **Slave Select Control:** Controls the SPI slave selection signal.

### Block Diagram

<p align="center">
<img src="https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core/raw/main/Design%20Architecture/APB_SPI_Master_Block_Diagram.png" alt="APB SPI Master Block Diagram" width="850"/>
</p>

## ⚙️ Key Features

- AMBA 3 APB slave interface.
- Five programmable 8-bit registers.
- Programmable SCLK divisor from 2 to 2048.
- Support for all four SPI modes (Mode 0–3).
- Configurable CPOL and CPHA.
- MSB-first and LSB-first data transmission.
- 8-bit serial data transmission and reception.
- MOSI and MISO communication.
- Run, Wait, and Stop operating modes.
- Programmable slave selection.

## 🧩 RTL Module Description

| RTL Module | Description |
|---|---|
| `APB_slave.v` | Implements the APB slave interface and register access. |
| `SPI_master.v` | Top-level SPI Master module. |
| `baud_genrator.v` | Generates the programmable SPI clock. |
| `shift_reg_block.v` | Handles serial data shifting. |
| `slave_select.v` | Controls slave selection. |

## 🗂️ Register Architecture

The design uses five 8-bit programmable registers.

| Register | Description |
|---|---|
| CR1 | SPI Control Register 1 |
| CR2 | SPI Control Register 2 |
| BR | Baud Rate Register |
| SR | Status Register |
| DR | Data Register |

## 🔄 SPI Operating Modes

The SPI Master supports all four standard SPI modes using CPOL and CPHA configuration.

| SPI Mode | CPOL | CPHA |
|---|---:|---:|
| Mode 0 | 0 | 0 |
| Mode 1 | 0 | 1 |
| Mode 2 | 1 | 0 |
| Mode 3 | 1 | 1 |

## 📡 SPI Communication Signals

| Signal | Description |
|---|---|
| SCLK | Serial Clock |
| MOSI | Master Out Slave In |
| MISO | Master In Slave Out |
| SS | Slave Select |

## 📁 Repository Structure

```text
APB-Based-SPI-Master-IP-Core/
│
├── RTL/
│   ├── APB_slave.v
│   ├── SPI_master.v
│   ├── baud_genrator.v
│   ├── shift_reg_block.v
│   └── slave_select.v
│
├── Testbench/
│
├── Design Architecture/
│   └── APB_SPI_Master_Block_Diagram.png
│
├── Simulation_Results/
│   ├── APB_Slave_1.png
│   ├── APB_Slave_2.png
│   ├── Baud-genrator.png
│   ├── SPI_Master_Top.png
│   ├── Shift_reg.png
│   └── Slave_Select.png
│
├── Documentation/
│   └── References/
│       └── SPI.pdf
│
├── Lint_Reports/
├── Synthesis_Reports/
└── README.md
```

## 🧪 Simulation and Verification

The RTL design was simulated using **ModelSim**.

Simulation waveforms were analyzed to verify the functionality of individual modules and the overall SPI Master operation.

The waveform results are organized module-wise in the `Simulation_Results` directory.

<p align="center">
<a href="https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core/tree/main/Simulation_Results">
<img src="https://img.shields.io/badge/VIEW%20ALL-WAVEFORM%20RESULTS-00BFFF?style=for-the-badge&logo=github" alt="View All Waveform Results"/>
</a>
</p>

## 🔍 RTL Lint Analysis

RTL lint analysis was performed using **Synopsys VC SpyGlass**.

| Lint Result | Count |
|---|---:|
| Fatal Errors | 0 |
| Errors | 0 |
| Warnings | 1 |
| Information Messages | 11 |

## 🛠️ Tools and Technologies

| Category | Tools / Technologies |
|---|---|
| HDL | Verilog HDL |
| Simulation | ModelSim |
| RTL Linting | Synopsys VC SpyGlass |
| Synthesis Tool | Synopsys Design Compiler |
| Version Control | Git and GitHub |

## 📚 References

**1. AMBA APB Protocol Specification – Arm**

- Document ID: ARM IHI 0024
- Covers APB architecture, signals, transfers, and operating states.
- [Read AMBA APB Protocol Specification](https://documentation-service.arm.com/static/63fe2c1356ea36189d4e79f3)

**2. SPI Block Guide V03.06 – Motorola**

- Document Number: S12SPIV3/D
- Covers SPI architecture, control registers, clock generation, transmission formats, and operating modes.
- [Read SPI Block Guide – PDF](https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core/blob/main/Documentation/References/SPI.pdf)

## 🚀 Future Improvements

- Detailed synthesis analysis.
- Static Timing Analysis (STA).
- Additional verification scenarios.
- Functional coverage analysis.
- RTL optimization.

## 👩‍💻 Author

**Pranali Nandre**

Electronics and Telecommunication Engineering Student

[GitHub Profile](https://github.com/pranalinandre29-glitch)

[APB-Based SPI Master IP Core Repository](https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core)

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0E7490,50:2563EB,100:6D28D9&height=100&section=footer" width="100%" alt="Animated footer"/>

**Designed and Developed using Verilog HDL**

</div>
