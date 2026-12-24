# APB-Based SPI Master IP Core

<p align="center">
  <strong>RTL Design | Verilog HDL | AMBA 3 APB | SPI Protocol</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HDL-Verilog-blue?style=for-the-badge" alt="Verilog HDL">
  <img src="https://img.shields.io/badge/Interface-AMBA%203%20APB-purple?style=for-the-badge" alt="AMBA APB">
  <img src="https://img.shields.io/badge/Protocol-SPI-orange?style=for-the-badge" alt="SPI">
  <img src="https://img.shields.io/badge/Simulation-ModelSim-green?style=for-the-badge" alt="ModelSim">
</p>

---

## 1. Project Overview

The **APB-Based SPI Master IP Core** is a Verilog HDL-based digital design that implements an SPI Master with an AMBA 3 APB Slave interface.

The APB interface provides a register-based mechanism for configuring and controlling SPI communication. The SPI Master manages serial data transmission and reception with an external SPI Slave device.

The design follows a modular architecture consisting of an APB Slave Interface, SPI Master Controller, Baud Rate Generator, Shift Register, and Slave Select Control.

## 2. Project Objectives

- Design an SPI Master using Verilog HDL.
- Implement an AMBA 3 APB Slave interface.
- Provide register-based configuration and control.
- Generate the SPI clock using a baud rate generator.
- Support serial data transmission and reception.
- Develop a modular and structured RTL design.
- Verify design functionality through simulation.

## 3. Key Features

- AMBA 3 APB Slave Interface
- SPI Master Controller
- Programmable Baud Rate Generator
- Serial Data Transmission and Reception
- Configurable Clock Polarity (CPOL)
- Configurable Clock Phase (CPHA)
- Configurable Data Bit Order
- Register-Based Configuration
- Modular RTL Architecture
- Functional Simulation using ModelSim

## 4. Design Architecture

The SPI Master IP Core consists of the following functional blocks:

1. APB Slave Interface
2. SPI Master Controller
3. Baud Rate Generator
4. Shift Register
5. Slave Select Control

### 4.1 Block Diagram

<p align="center">
  <img src="./Design%20Architecture/APB_SPI_Master_Block_Diagram.png" alt="APB-Based SPI Master IP Core Architecture" width="900">
</p>

<p align="center">
  <em>Figure 1: APB-Based SPI Master IP Core Block Diagram</em>
</p>

### 4.2 Functional Block Description

**APB Slave Interface**
- Receives APB address, control, and data signals.
- Handles APB read and write transactions.
- Provides access to internal configuration and status registers.

**SPI Master Controller**
- Coordinates SPI communication.
- Controls the operation of the functional blocks.
- Manages the SPI transfer process.

**Baud Rate Generator**
- Generates the SPI serial clock according to the programmed baud rate settings.

**Shift Register**
- Handles serial data shifting.
- Supports MOSI transmission and MISO reception.

**Slave Select Control**
- Generates the slave select signal.
- Controls the selected SPI slave device.

## 5. RTL Design Implementation

The RTL design is divided into five Verilog modules.

| RTL File | Description |
|---|---|
| `APB_slave.v` | APB slave interface |
| `SPI_master.v` | Top-level SPI Master design |
| `baud_genrator.v` | Baud rate clock generation |
| `shift_reg_block.v` | Serial data shifting |
| `slave_select.v` | Slave selection control |

## 6. APB Register Interface

The design uses internal registers for configuration, status monitoring, and data transfer.

| Register | Description |
|---|---|
| CR1 | SPI control configuration |
| CR2 | Additional SPI control configuration |
| BR | Baud rate configuration |
| SR | SPI status information |
| DR | Data transmission and reception |

### 6.1 Control Register 1 (CR1)

- SPIE – SPI Interrupt Enable
- SPE – SPI Enable
- SPTIE – SPI Transmit Interrupt Enable
- MSTR – Master Mode Select
- CPOL – Clock Polarity
- CPHA – Clock Phase
- SSOE – Slave Select Output Enable
- LSBFE – LSB First Enable

### 6.2 Control Register 2 (CR2)

- MODFEN – Mode Fault Enable
- BIDIROE – Bidirectional Output Enable
- SPISWAI – SPI Stop in Wait Mode
- SPC0 – SPI Pin Control

### 6.3 Baud Rate Register (BR)

- SPPR – Serial Prescaler
- SPR – Serial Rate

### 6.4 Status Register (SR)

- SPIF – SPI Transfer Complete Flag
- SPTEF – SPI Transmit Buffer Empty Flag
- MODF – Mode Fault Flag

### 6.5 Data Register (DR)

The data register is used for SPI data transmission and reception.

## 7. Baud Rate Calculation

The SPI clock frequency is determined by the programmed prescaler and rate values.

\[
SCLK = \frac{PCLK}{(SPPR+1)\times 2^{(SPR+1)}}
\]

Where:

- SCLK – SPI Clock
- PCLK – Peripheral Clock
- SPPR – Prescaler Value
- SPR – Rate Value

## 8. Simulation and Waveform Analysis

Functional simulation was performed using ModelSim. The following waveforms document the operation of the top-level design and individual functional blocks.

### 8.1 Top-Level SPI Master Simulation

<p align="center">
  <img src="./Simulation_Results/SPI_Master_Top.png" alt="SPI Master Top-Level Waveform" width="950">
</p>

<p align="center"><em>Figure 2: SPI Master Top-Level Simulation</em></p>

---

### 8.2 APB Slave Interface – Waveform 1

<p align="center">
  <img src="./Simulation_Results/APB_Slave_1.png" alt="APB Slave Waveform 1" width="950">
</p>

<p align="center"><em>Figure 3: APB Slave Interface Simulation 1</em></p>

### 8.3 APB Slave Interface – Waveform 2

<p align="center">
  <img src="./Simulation_Results/APB_Slave_2.png" alt="APB Slave Waveform 2" width="950">
</p>

<p align="center"><em>Figure 4: APB Slave Interface Simulation 2</em></p>

---

### 8.4 Baud Rate Generator Simulation

<p align="center">
  <img src="./Simulation_Results/Baud-genrator.png" alt="Baud Rate Generator Waveform" width="950">
</p>

<p align="center"><em>Figure 5: Baud Rate Generator Simulation</em></p>

---

### 8.5 Shift Register Simulation

<p align="center">
  <img src="./Simulation_Results/Shift_reg.png" alt="Shift Register Waveform" width="950">
</p>

<p align="center"><em>Figure 6: Shift Register Simulation</em></p>

---

### 8.6 Slave Select Simulation

<p align="center">
  <img src="./Simulation_Results/Slave_Select.png" alt="Slave Select Waveform" width="950">
</p>

<p align="center"><em>Figure 7: Slave Select Simulation</em></p>

## 9. Testbench Development

Individual testbench files are maintained separately to verify the RTL modules.

| Testbench File | Verification Target |
|---|---|
| `APB_slave_tb.v` | APB Slave |
| `SPI_master_tb.v` | SPI Master |
| `baud_genrator_tb.v` | Baud Rate Generator |
| `shift_reg_block_tb.v` | Shift Register |
| `slave_select_tb.v` | Slave Select |

## 10. Lint Analysis

RTL quality checks were performed. The supplied lint management summary reported the following results.

| Stage | Fatal | Errors | Warnings | Infos |
|---|---:|---:|---:|---:|
| DESIGN_READ | 0 | 0 | 1 | 0 |
| LANGUAGE_CHECK | 0 | 0 | 0 | 1 |
| STRUCTURAL_CHECK | 0 | 0 | 0 | 10 |
| **Total** | **0** | **0** | **1** | **11** |

### Lint Summary

- No fatal errors reported.
- No errors reported.
- One warning reported during DESIGN_READ.
- Eleven informational messages reported.

The reported warning should be reviewed to determine whether any RTL correction is required.

## 11. Tools and Technologies

| Category | Technology |
|---|---|
| Hardware Description Language | Verilog HDL |
| Bus Interface | AMBA 3 APB |
| Communication Protocol | SPI |
| Simulation Tool | ModelSim |
| RTL Quality Analysis | Lint |

## 12. Repository Structure

```text
APB-Based-SPI-Master-IP-Core/
│
├── Design Architecture/
│   └── APB_SPI_Master_Block_Diagram.png
│
├── RTL/
│   ├── APB_slave.v
│   ├── SPI_master.v
│   ├── baud_genrator.v
│   ├── shift_reg_block.v
│   └── slave_select.v
│
├── Testbench/
│   ├── APB_slave_tb.v
│   ├── SPI_master_tb.v
│   ├── baud_genrator_tb.v
│   ├── shift_reg_block_tb.v
│   └── slave_select_tb.v
│
├── Simulation_Results/
│   ├── APB_Slave_1.png
│   ├── APB_Slave_2.png
│   ├── Baud-genrator.png
│   ├── SPI_Master_Top.png
│   ├── Shift_reg.png
│   └── Slave_Select.png
│
├── Lint_Reports/
│
├── Synthesis_Reports/
│
└── README.md
```

## 13. Project Status

- [x] RTL Design
- [x] Testbench Development
- [x] Functional Simulation
- [x] Simulation Waveform Documentation
- [x] Design Architecture Documentation
- [x] Lint Analysis

## 14. Future Enhancements

- Advanced SystemVerilog-Based Verification
- Functional Coverage Analysis
- Assertions-Based Verification
- UVM-Based Verification

## 15. Author

**Pranali Nandre**

Electronics and Telecommunication Engineering

**GitHub:** [pranalinandre29-glitch](https://github.com/pranalinandre29-glitch)

**Project:** APB-Based SPI Master IP Core

---

<p align="center">
  <strong>APB-Based SPI Master IP Core</strong><br>
  <em>Designing, Simulating and Verifying Digital Hardware</em>
</p>
