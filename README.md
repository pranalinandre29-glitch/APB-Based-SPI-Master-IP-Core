# APB-Based SPI Master IP Core

**A Verilog HDL-based SPI Master IP Core with an AMBA 3 APB Slave Interface.**

[![Language](https://img.shields.io/badge/Language-Verilog-blue)](https://en.wikipedia.org/wiki/Verilog)
[![Interface](https://img.shields.io/badge/Interface-AMBA%203%20APB-orange)](https://developer.arm.com/Architectures/AMBA)
[![Simulation](https://img.shields.io/badge/Simulation-ModelSim-green)](https://www.intel.com/content/www/us/en/software/programmable/quartus-prime/model-sim.html)
[![Project Status](https://img.shields.io/badge/Status-Completed-success)](https://github.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core)
 
## 1. Project Overview

The **APB-Based SPI Master IP Core** is designed using Verilog HDL. It implements an SPI Master with an AMBA 3 APB slave interface.

The APB interface allows a processor to configure and control SPI communication through internal registers. The SPI Master supports serial data transmission and reception with an external SPI slave device.

## 2. Key Features

- AMBA 3 APB Slave Interface
- SPI Master Communication
- Configurable Clock Polarity (CPOL)
- Configurable Clock Phase (CPHA)
- Configurable Bit Order (LSB First / MSB First)
- 8-bit Data Transmission and Reception
- Programmable Baud Rate Generator
- Internal Register-Based Configuration
- Verilog HDL Design
- Functional Simulation using ModelSim

## 3. Design Architecture

The SPI Master IP consists of the following main blocks:

1. APB Slave Interface
2. SPI Master Controller
3. Baud Rate Generator
4. Shift Register Block
5. Slave Select Logic

### Block Diagram

![APB-Based SPI Master Block Diagram](./Design%20Architecture/APB_SPI_Master_Block_Diagram.png)

## 4. RTL Design Modules

| File Name | Description |
|---|---|
| `APB_slave.v` | APB slave interface |
| `SPI_master.v` | Top-level SPI master module |
| `baud_genrator.v` | Baud rate generation |
| `shift_reg_block.v` | Serial data shifting |
| `slave_select.v` | Slave selection logic |

## 5. Register Map

| Address | Register | Access |
|---|---|---|
| 0x0 | CR1 | Read / Write |
| 0x1 | CR2 | Read / Write |
| 0x2 | BR | Read / Write |
| 0x3 | SR | Read Only |
| 0x5 | DR | Read / Write |

### 5.1 Control Register 1 (CR1)

CR1 is used to configure SPI communication.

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

The baud rate register controls the SPI clock frequency.

- SPPR – Serial Prescaler
- SPR – Serial Rate

### 5.4 Status Register (SR)

- SPIF – SPI Transfer Complete Flag
- SPTEF – SPI Transmit Buffer Empty Flag
- MODF – Mode Fault Flag

### 5.5 Data Register (DR)

The data register is used for transmitting and receiving SPI data.

## 6. Baud Rate Calculation

The SPI clock frequency is calculated using:

\[
SCLK = \frac{PCLK}{(SPPR+1)\times 2^{(SPR+1)}}
\]

Where:

- SCLK = SPI Clock
- PCLK = Peripheral Clock
- SPPR = Prescaler Value
- SPR = Rate Value

## 7. Simulation Results

The design was simulated using **ModelSim**.

### 7.1 SPI Master Top-Level Waveform

### 7.1 SPI Master Top-Level Waveform

![SPI Master Top-Level Waveform](https://raw.githubusercontent.com/pranalinandre29-glitch/APB-Based-SPI-Master-IP-Core/main/Simulation_Results/SPI_Master_Top.png)

### 7.2 APB Slave Waveform 1

![APB Slave Waveform 1](./Simulation_Results/APB_Slave_1.png)

### 7.3 APB Slave Waveform 2

![APB Slave Waveform 2](./Simulation_Results/APB_Slave_2.png)

### 7.4 Baud Rate Generator Waveform

![Baud Rate Generator Waveform](./Simulation_Results/Baud-genrator.png)

### 7.5 Shift Register Waveform

![Shift Register Waveform](./Simulation_Results/Shift_reg.png)

### 7.6 Slave Select Waveform

![Slave Select Waveform](./Simulation_Results/Slave_Select.png)

## 8. Tools and Technologies

- **HDL:** Verilog
- **Simulation Tool:** ModelSim
- **Design Interface:** AMBA 3 APB
- **Communication Protocol:** SPI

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
│   └── [Your actual testbench filename]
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
- [x] Simulation Waveforms
- [x] Block Diagram
- [x] Lint Reports
- [x] Synthesis Reports

## 11. Future Enhancements

- SPI Slave Implementation
- Advanced Verification using SystemVerilog
- Functional Coverage Analysis
- UVM-Based Verification

## 12. Author

**Pranali Nandre**

Electronics and Telecommunication Engineering

**GitHub:** [pranalinandre29-glitch](https://github.com/pranalinandre29-glitch)

**Project:** APB-Based SPI Master IP Core
