# APB-Based-SPI-Master-IP-Core
Design and Implementation of an APB-Based SPI Master IP Core using Verilog HDL
<div align="center">

![Verilog](https://img.shields.io/badge/HDL-Verilog-blue)
![Protocol](https://img.shields.io/badge/Interface-AMBA%20APB-green)
![Communication](https://img.shields.io/badge/Protocol-SPI-orange)
![Domain](https://img.shields.io/badge/Domain-VLSI%20Design-purple)

</div>


# APB-Based SPI Master IP Core

**A Verilog HDL-based SPI Master IP Core with an AMBA 3 APB Slave Interface.**

[![Language](https://img.shields.io/badge/Language-Verilog-blue)](https://en.wikipedia.org/wiki/Verilog)
[![Interface](https://img.shields.io/badge/Interface-AMBA%203%20APB-orange)](https://developer.arm.com/Architectures/AMBA)
[![Simulation](https://img.shields.io/badge/Simulation-ModelSim-green)](https://www.intel.com/content/www/us/en/software/programmable/quartus-prime/model-sim.html)
[![Project Status](https://img.shields.io/badge/Status-Completed-success)](https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core)

---

## 1. Project Overview

The **APB-Based SPI Master IP Core** is a digital design project developed using Verilog HDL. It integrates an SPI Master controller with an AMBA 3 APB slave interface for register-based configuration and control.

The APB interface provides access to internal control, status, baud-rate, and data registers. The SPI Master controller manages serial data transmission and reception through MOSI and MISO signals.

The design follows a modular RTL architecture, with separate modules for APB communication, baud-rate generation, shift-register operations, and slave selection.

**Top-Level Module:** `SPI_master`

## 2. Key Features

- AMBA 3 APB slave interface.
- Five 8-bit registers.
- Programmable SPI clock divider.
- SCLK divisor range from 2 to 2048.
- Configurable Clock Polarity (CPOL).
- Configurable Clock Phase (CPHA).
- Configurable bit order (LSBFE).
- 8-bit serial data transmission and reception.
- MOSI and MISO communication.
- Run, wait, and stop modes.

## 3. Design Architecture

The SPI Master IP Core consists of multiple functional blocks integrated through the top-level module.

### Block Diagram

![APB-Based SPI Master Block Diagram](Design%20Architecture/YOUR_BLOCK_DIAGRAM_FILENAME.png)

*Figure 1: Hand-drawn architecture of the APB-Based SPI Master IP Core.*

### Functional Block Description

| Block | Description |
|---|---|
| SPI Master | Top-level module integrating the functional blocks. |
| APB Slave | Handles APB transactions and register operations. |
| Baud Generator | Generates SPI clock (SCLK) and transfer strobes. |
| Shift Register | Handles parallel-to-serial and serial-to-parallel data conversion. |
| Slave Select | Controls the slave select signal and transfer status. |

## 4. RTL Module Description

| RTL Module | Function |
|---|---|
| `SPI_master` | Top-level integration module |
| `APB_slave` | APB interface and register control |
| `Baud_genrator` | SPI baud-rate and clock generation |
| `Slave_Select` | Slave selection control |
| `Shift_Reg` | Serial data transmission and reception |

## 5. Register Map

The APB interface provides access to the following registers:

| Address | Register | Access | Reset Value | Description |
|---|---|---|---|---|
| `0x0` | CR1 | R/W | `0x04` | SPI control register 1 |
| `0x1` | CR2 | R/W | `0x00` | SPI control register 2 |
| `0x2` | BR | R/W | `0x00` | Baud-rate configuration |
| `0x3` | SR | R | `0x20` | SPI status register |
| `0x5` | DR | R/W | `0x00` | Transmit and receive data |

### Register Bit Description

- **CR1:** SPIE, SPE, SPTIE, MSTR, CPOL, CPHA, SSOE, LSBFE.
- **CR2:** MODFEN, BIDIROE, SPISWAI, SPC0.
- **BR:** SPPR and SPR baud-rate prescaler fields.
- **SR:** SPIF, SPTEF and MODF status flags.
- **DR:** SPI transmit and receive data.

### SPI Clock Equation

The SPI clock is generated using the programmed baud-rate prescaler:

`SCLK = PCLK / ((SPPR + 1) * 2^(SPR + 1))`

Where:

- `PCLK` = APB clock.
- `SPPR` = SPI baud-rate prescaler.
- `SPR` = SPI baud-rate selection field.

## 6. Simulation and Functional Verification

The design was simulated using **ModelSim** with a Verilog testbench.

### Simulation Test Scenario

| Parameter | Configuration |
|---|---|
| SPI Mode | Mode 3 |
| CPOL | 1 |
| CPHA | 1 |
| Bit Order | LSB First |
| Transmitted Data | `0xCD` |
| Received Data | `0x55` |
| Simulation Tool | ModelSim |

The simulation test scenario verifies SPI serial data transmission and reception through MOSI and MISO.

### Simulation Waveforms

#### Top-Level Simulation

![Top Level Waveform](Simulation_Results/YOUR_TOP_LEVEL_WAVEFORM.png)

#### APB Bus Transactions

![APB Bus Waveform](Simulation_Results/YOUR_APB_WAVEFORM.png)

#### APB Register Operations

![APB Register Waveform](Simulation_Results/YOUR_REGISTER_WAVEFORM.png)

#### Baud Rate Generator

![Baud Generator Waveform](Simulation_Results/YOUR_BAUD_WAVEFORM.png)

#### Shift Register

![Shift Register Waveform](Simulation_Results/YOUR_SHIFT_REGISTER_WAVEFORM.png)

#### Slave Select

![Slave Select Waveform](Simulation_Results/YOUR_SLAVE_SELECT_WAVEFORM.png)

## 7. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Verilog HDL | RTL Design |
| ModelSim | Functional Simulation |
| AMBA 3 APB | Peripheral Bus Interface |
| GitHub | Version Control and Project Documentation |
| Lint Tool | RTL Lint Analysis |
| Synthesis Tool | Logic Synthesis |

## 8. Lint Analysis

Lint analysis is performed to check RTL coding quality and identify potential design issues.

The lint report is maintained in the `Lint_Reports` directory.

## 9. Logic Synthesis

Logic synthesis is performed to convert the RTL design into a gate-level representation.

The synthesis reports are maintained in the `Synthesis_Reports` directory.

## 10. Repository Structure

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
│   └── SPI_master_tb.v
│
├── Simulation_Results/
│   └── Simulation waveform screenshots
│
├── Design Architecture/
│   └── Block diagram image
│
├── Lint_Reports/
│   └── Lint analysis reports
│
├── Synthesis_Reports/
│   └── Synthesis reports
│
└── README.md
```

## 11. Project Status

- [x] RTL Design
- [x] Testbench Development
- [x] Functional Simulation
- [x] Lint Analysis
- [x] Logic Synthesis
- [x] Project Documentation

## 12. Future Improvements

- Extended verification across different SPI modes.
- Additional functional test scenarios.
- Further RTL optimization.
- Additional synthesis and timing analysis.

## 13. References

1. [AMBA APB Protocol Specification – Arm](https://developer.arm.com/documentation/ihi0024/latest/)
2. SPI Block Guide V03.06 – Motorola, Document S12SPIV3/D.

## 14. Author

**Pranali Jingonda Nandre**

Electronics and Telecommunication Engineering

**Technical Interests:** RTL Design | Verilog HDL | Digital Design | Functional Verification | VLSI Design

**GitHub Profile:** [pranalinandre29-glitch](https://github.com/pranalinandre29-glitch)

**Project Repository:** [APB-Based SPI Master IP Core](https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core)

---

*Designed and implemented using Verilog HDL as part of practical learning in RTL Design and VLSI Engineering.*
