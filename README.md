# APB-Based SPI Master IP Core

**A Verilog HDL-based SPI Master IP Core with an AMBA 3 APB Slave Interface.**

[![Language](https://img.shields.io/badge/Language-Verilog-blue)](https://en.wikipedia.org/wiki/Verilog)
[![Interface](https://img.shields.io/badge/Interface-AMBA%203%20APB-orange)](https://developer.arm.com/Architectures/AMBA)
[![Simulation](https://img.shields.io/badge/Simulation-ModelSim-green)](https://www.intel.com/content/www/us/en/software/programmable/quartus-prime/model-sim.html)
[![Project Status](https://img.shields.io/badge/Status-Completed-success)](https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core)

 # APB-Based SPI Master IP Core

\<p align="center">   \<strong>Verilog HDL | AMBA 3 APB | SPI Protocol | ModelSim\</strong> \</p>

---

## 1. Project Overview

The **APB-Based SPI Master IP Core** is a Verilog HDL-based design that implements an SPI Master with an AMBA 3 APB Slave interface.

The APB interface allows a processor to configure and control SPI communication through internal registers. The SPI Master handles serial data transmission and reception with an external SPI Slave device.

The design is divided into multiple functional blocks to provide a modular and structured implementation.

## 2. Key Features

- AMBA 3 APB Slave Interface
- SPI Master Communication
- Configurable Clock Polarity (CPOL)
- Configurable Clock Phase (CPHA)
- Configurable Bit Order (LSB First / MSB First)
- 8-bit Data Transmission and Reception
- Programmable Baud Rate Generator
- Internal Register-Based Configuration
- Modular RTL Architecture
- Functional Simulation using ModelSim

## 3. Design Architecture

The SPI Master IP Core consists of the following major functional blocks:

1. APB Slave Interface
2. SPI Master Controller
3. Baud Rate Generator
4. Shift Register Block
5. Slave Select Logic

### 3.1 Block Diagram

\<p align="center">
&#x20; \<img src="./Design%20Architecture/APB_SPI_Master_Block_Diagram.png" alt="APB-Based SPI Master Architecture" width="850">
\</p>

\<p align="center">
&#x20; \<em>Figure 1: APB-Based SPI Master IP Core Architecture\</em>
\</p>

## 4. RTL Design Modules

| RTL File            | Description                        |
| ------------------- | ---------------------------------- |
| `APB_slave.v`       | Implements the APB slave interface |
| `SPI_master.v`      | Top-level SPI Master module        |
| `baud_genrator.v`   | Generates the baud rate clock      |
| `shift_reg_block.v` | Handles serial data shifting       |
| `slave_select.v`    | Implements slave selection logic   |

## 5. Register Map

The SPI Master uses internal registers for configuration, status monitoring, and data transfer.

| Address | Register | Access       |
| ------- | -------- | ------------ |
| 0x0     | CR1      | Read / Write |
| 0x1     | CR2      | Read / Write |
| 0x2     | BR       | Read / Write |
| 0x3     | SR       | Read Only    |
| 0x5     | DR       | Read / Write |

### 5.1 Control Register 1 (CR1)

- SPIE – SPI Interrupt Enable
- SPE – SPI Enable
- SPTIE – SPI Transmit Interrupt Enable
- MSTR – Master Mode Select
- CPOL – Clock Polarity
- CPHA – Clock Phase
- SSOE – Slave Select Output Enable
- LSBFE – LSB First Enable

### 5.2 Control Register 2 (CR2)

- MODFEN – Mode Fault Enable
- BIDIROE – Bidirectional Output Enable
- SPISWAI – SPI Stop in Wait Mode
- SPC0 – SPI Pin Control

### 5.3 Baud Rate Register (BR)

- SPPR – Serial Prescaler
- SPR – Serial Rate

### 5.4 Status Register (SR)

- SPIF – SPI Transfer Complete Flag
- SPTEF – SPI Transmit Buffer Empty Flag
- MODF – Mode Fault Flag

### 5.5 Data Register (DR)

The data register is used for transmitting and receiving SPI data.

## 6. Baud Rate Calculation

The SPI clock frequency is calculated using the following equation:

[
SCLK = \frac{PCLK}{(SPPR+1)\times 2^{(SPR+1)}}
]

Where:

- SCLK = SPI Clock
- PCLK = Peripheral Clock
- SPPR = Prescaler Value
- SPR = Rate Value

---

## 7. Simulation and Waveform Results

Functional simulation was performed using **ModelSim** to observe the operation of the SPI Master and its individual functional blocks.

### 7.1 Top-Level SPI Master

This waveform illustrates the overall SPI Master operation, including the APB interface and SPI data transfer.

\<p align="center">
&#x20; \<img src="./Simulation_Results/SPI_Master_Top.png" alt="SPI Master Top-Level Waveform" width="850">
\</p>

\<p align="center">
&#x20; \<em>Figure 2: SPI Master Top-Level Simulation\</em>
\</p>

---

### 7.2 APB Slave Interface

The following waveforms illustrate APB slave interface transactions.

\<p align="center">
&#x20; \<img src="./Simulation_Results/APB_Slave_1.png" alt="APB Slave Waveform 1" width="850">
\</p>

\<p align="center">
&#x20; \<em>Figure 3: APB Slave Simulation – 1\</em>
\</p>

\<p align="center">
&#x20; \<img src="./Simulation_Results/APB_Slave_2.png" alt="APB Slave Waveform 2" width="850">
\</p>

\<p align="center">
&#x20; \<em>Figure 4: APB Slave Simulation – 2\</em>
\</p>

---

### 7.3 Baud Rate Generator

This waveform demonstrates the generated baud rate clock signals.

\<p align="center">
&#x20; \<img src="./Simulation_Results/Baud-genrator.png" alt="Baud Rate Generator Waveform" width="850">
\</p>

\<p align="center">
&#x20; \<em>Figure 5: Baud Rate Generator Simulation\</em>
\</p>

---

### 7.4 Shift Register

This waveform illustrates the shift register operation during serial data transfer.

\<p align="center">
&#x20; \<img src="./Simulation_Results/Shift_reg.png" alt="Shift Register Waveform" width="850">
\</p>

\<p align="center">
&#x20; \<em>Figure 6: Shift Register Simulation\</em>
\</p>

---

### 7.5 Slave Select Logic

This waveform illustrates the slave selection signal operation.

\<p align="center">
&#x20; \<img src="./Simulation_Results/Slave_Select.png" alt="Slave Select Waveform" width="850">
\</p>

\<p align="center">
&#x20; \<em>Figure 7: Slave Select Simulation\</em>
\</p>

---

## 8. Tools and Technologies

| Category                      | Tool / Technology |
| ----------------------------- | ----------------- |
| Hardware Description Language | Verilog HDL       |
| Simulation                    | ModelSim          |
| Bus Interface                 | AMBA 3 APB        |
| Communication Protocol        | SPI               |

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
│   └── Your_Testbench_File.v
│
├── Simulation_Results/
│   ├── SPI_Master_Top.png
│   ├── APB_Slave_1.png
│   ├── APB_Slave_2.png
│   ├── Baud-genrator.png
│   ├── Shift_reg.png
│   └── Slave_Select.png
│
├── Design Architecture/
│   └── APB_SPI_Master_Block_Diagram.png
│
├── Lint_Reports/
│
├── Synthesis_Reports/
│
└── README.md
```

## 10. Project Status

- [x] RTL Design
- [x] Testbench Development
- [x] Functional Simulation
- [x] Simulation Waveform Documentation
- [x] Design Architecture Documentation
- [ ] Lint Reports
- [ ] Synthesis Reports

## 11. Future Enhancements

- SPI Slave Implementation
- SystemVerilog-Based Verification
- Functional Coverage Analysis
- UVM-Based Verification

## 12. Author

**Pranali Nandre**

Electronics and Telecommunication Engineering

**GitHub:** [pranalinandre29-glitch](https://github.com/pranalinandre29-glitch)

**Project:** APB-Based SPI Master IP Core

---

\<p align="center">
&#x20; \<strong>Thank You for Visiting My Project!\</strong>
\</p>
