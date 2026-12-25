&#x20;\<div align="center">

# APB-Based SPI Master IP Core

\<img src="[https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&pause=1000&color=00D9FF&center=true&vCenter=true&width=650&lines=APB-Based+SPI+Master+IP+Core;RTL+Design+using+Verilog+HDL;AMBA+3+APB+and+SPI+Protocol](https://readme-typing-svg.demolab.com?font=Fira+Code\&weight=600\&size=23\&pause=1000\&color=00D9FF\&center=true\&vCenter=true\&width=650\&lines=APB-Based+SPI+Master+IP+Core;RTL+Design+using+Verilog+HDL;AMBA+3+APB+and+SPI+Protocol)" alt="Animated Project Title" />

\<p> \<img src="[https://img.shields.io/badge/Language-Verilog%20HDL-blue?style=for-the-badge](https://img.shields.io/badge/Language-Verilog%20HDL-blue?style=for-the-badge)" alt="Verilog HDL"/> \<img src="[https://img.shields.io/badge/Bus-AMBA%203%20APB-0E7490?style=for-the-badge](https://img.shields.io/badge/Bus-AMBA%203%20APB-0E7490?style=for-the-badge)" alt="AMBA APB"/> \<img src="[https://img.shields.io/badge/Protocol-SPI-6D28D9?style=for-the-badge](https://img.shields.io/badge/Protocol-SPI-6D28D9?style=for-the-badge)" alt="SPI"/> \<img src="[https://img.shields.io/badge/Simulation-ModelSim-green?style=for-the-badge](https://img.shields.io/badge/Simulation-ModelSim-green?style=for-the-badge)" alt="ModelSim"/> \</p>

**Design and Implementation of an APB-Based SPI Master IP Core using Verilog HDL**

\</div>

---

## 1. Project Overview

The **APB-Based SPI Master IP Core** is a Verilog HDL-based digital design that integrates an SPI Master controller with an AMBA 3 APB slave interface.

The APB interface provides a register-based mechanism to configure and control SPI communication. The SPI Master handles serial data transmission and reception through MOSI and MISO signals, synchronized by a programmable serial clock.

The design is organized into modular RTL blocks for APB register access, SPI control, baud-rate generation, serial data shifting, and slave selection.

## 2. Project Objectives

- Design an SPI Master controller using Verilog HDL.
- Integrate an AMBA 3 APB slave interface.
- Implement programmable control and data registers.
- Generate a programmable SPI serial clock.
- Support all four SPI communication modes.
- Support MSB-first and LSB-first data transfer.
- Develop modular RTL architecture.
- Verify the design through simulation and waveform analysis.

## 3. Block Diagram

The following diagram represents the top-level architecture of the APB-Based SPI Master IP Core.

\<p align="center">
\<img src="[https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core/raw/main/Design%20Architecture/APB_SPI_Master_Block_Diagram.png](https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core/raw/main/Design%20Architecture/APB_SPI_Master_Block_Diagram.png)" alt="APB SPI Master Block Diagram" width="850"/>
\</p>

**Architecture Description:**

- **APB Slave Interface:** Provides register read and write access through the APB interface.
- **SPI Master Controller:** Coordinates SPI operations and controls the transfer process.
- **Baud Rate Generator:** Generates the programmable SPI clock.
- **Shift Register Block:** Handles serial data shifting for transmission and reception.
- **Slave Select Control:** Manages the slave selection signal.

## 4. Key Features

- AMBA 3 APB slave interface.
- Five 8-bit programmable registers.
- Programmable SCLK clock divisor from 2 to 2048.
- Support for SPI Modes 0, 1, 2 and 3.
- Configurable clock polarity (CPOL).
- Configurable clock phase (CPHA).
- MSB-first and LSB-first data transfer.
- 8-bit serial data transmission and reception.
- MOSI and MISO communication.
- Run, Wait and Stop operating modes.
- Programmable slave select control.

## 5. RTL Architecture

The design is divided into five main RTL modules.

| RTL Module          | Function                          |
| ------------------- | --------------------------------- |
| `APB_slave.v`       | APB interface and register access |
| `SPI_master.v`      | Top-level SPI Master controller   |
| `baud_genrator.v`   | Programmable SPI clock generation |
| `shift_reg_block.v` | Serial data shifting              |
| `slave_select.v`    | Slave selection control           |

### 5.1 APB Slave Interface

The APB slave interface connects the SPI Master IP to an APB-based system.

It provides access to the internal SPI configuration and data registers through APB read and write operations.

### 5.2 SPI Master Controller

The SPI Master controller coordinates the complete SPI communication process.

It manages the SPI control operation, data transfer, clock configuration and slave selection.

### 5.3 Baud Rate Generator

The baud rate generator produces the SPI serial clock based on the programmed clock divisor.

**Supported divisor range:** 2 to 2048.

### 5.4 Shift Register Block

The shift register block handles 8-bit serial data transmission and reception.

It supports:

- MSB-first transmission.
- LSB-first transmission.
- MOSI serial output.
- MISO serial input.

### 5.5 Slave Select Control

The slave select block manages the selection of the target SPI slave device during communication.

## 6. Register Architecture

The design contains five programmable 8-bit registers.

| Register | Description            |
| -------- | ---------------------- |
| CR1      | SPI Control Register 1 |
| CR2      | SPI Control Register 2 |
| BR       | Baud Rate Register     |
| SR       | Status Register        |
| DR       | Data Register          |

These registers are used for SPI configuration, clock programming, status monitoring and data handling.

## 7. SPI Communication Modes

The SPI Master supports all four standard SPI modes.

| SPI Mode | CPOL | CPHA |
| -------- | ---: | ---: |
| Mode 0   |    0 |    0 |
| Mode 1   |    0 |    1 |
| Mode 2   |    1 |    0 |
| Mode 3   |    1 |    1 |

**CPOL:** Controls the idle polarity of the SPI clock.

**CPHA:** Controls the clock edge used for data sampling.

## 8. SPI Interface Signals

| Signal | Description                          |
| ------ | ------------------------------------ |
| SCLK   | Serial Clock generated by the Master |
| MOSI   | Master Out, Slave In                 |
| MISO   | Master In, Slave Out                 |
| SS     | Slave Select                         |

## 9. Repository Structure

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

## 10. Simulation and Verification

The RTL design was simulated using **ModelSim**.

Simulation waveforms are organized module-wise to analyze the behavior of individual design blocks and the integrated SPI Master.

\<div align="center">

\<a href="[https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core/tree/main/Simulation_Results](https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core/tree/main/Simulation_Results)">
\<img src="[https://img.shields.io/badge/VIEW%20ALL-WAVEFORM%20RESULTS-00BFFF?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/VIEW%20ALL-WAVEFORM%20RESULTS-00BFFF?style=for-the-badge\&logo=github\&logoColor=white)" alt="View All Waveform Results"/>
\</a>

\</div>

## 11. Lint Analysis

RTL lint analysis was performed using **Synopsys VC SpyGlass**.

| Lint Result          | Count |
| -------------------- | ----: |
| Fatal Errors         |     0 |
| Errors               |     0 |
| Warnings             |     1 |
| Information Messages |    11 |

The lint analysis was used to examine RTL coding quality and identify potential design issues.

## 12. Tools and Technologies

| Category                      | Tools / Technologies     |
| ----------------------------- | ------------------------ |
| Hardware Description Language | Verilog HDL              |
| Simulation                    | ModelSim                 |
| RTL Lint Analysis             | Synopsys VC SpyGlass     |
| Synthesis Tool                | Synopsys Design Compiler |
| Version Control               | Git and GitHub           |

## 13. References

The following technical documents are useful references for understanding the protocols used in this project.

**1. AMBA APB Protocol Specification – Arm**

- Document ID: ARM IHI 0024
- Covers APB architecture, signals, transfers and operating states.
- [Read the official Arm APB specification](https://documentation-service.arm.com/static/63fe2c1356ea36189d4e79f3)

**2. SPI Block Guide V03.06 – Motorola**

- Document Number: S12SPIV3/D
- Covers SPI architecture, control registers, clock generation, transmission formats and SPI operating modes.
- [View the SPI reference PDF in this repository](https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core/blob/main/Documentation/References/SPI.pdf)

## 14. Future Improvements

- Detailed synthesis analysis.
- Static timing analysis.
- Additional verification scenarios.
- Functional coverage analysis.
- Further RTL optimization.

## 15. Author

**Pranali Nandre**

Electronics and Telecommunication Engineering Student

- GitHub: [pranalinandre29-glitch](https://github.com/pranalinandre29-glitch)
- Project: [APB-Based SPI Master IP Core](https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core)

---

\<div align="center">

**RTL Design | Digital Systems | Functional Verification**

*Design. Develop. Verify.*

\<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:0E7490,50:2563EB,100:6D28D9&height=100&section=footer](https://capsule-render.vercel.app/api?type=waving\&color=0:0E7490,50:2563EB,100:6D28D9\&height=100\&section=footer)" width="100%" alt="Animated footer"/>

\</div>
