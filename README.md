 <div align="center">

# APB-Based SPI Master IP Core

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&pause=1000&color=00D9FF&center=true&vCenter=true&width=650&lines=APB-Based+SPI+Master+IP+Core;RTL+Design+using+Verilog+HDL;AMBA+3+APB+%7C+SPI+Protocol" alt="Animated Project Title" />

<p>
<img src="https://img.shields.io/badge/Language-Verilog%20HDL-blue?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Bus-AMBA%203%20APB-0E7490?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Protocol-SPI-6D28D9?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Simulation-ModelSim-green?style=for-the-badge"/>
</p>

**Design and Implementation of an APB-Based SPI Master IP Core using Verilog HDL**

</div>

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

<p align="center">
<img src="Design%20Architecture/APB_SPI_Master_Block_Diagram.png" alt="APB SPI Master Block Diagram" width="850"/>
</p>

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

| RTL Module | Function |
|---|---|
| `APB_slave.v` | APB interface and register access |
| `SPI_master.v` | Top-level SPI Master controller |
| `baud_genrator.v` | Programmable SPI clock generation |
| `shift_reg_block.v` | Serial data shifting |
| `slave_select.v` | Slave selection control |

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

| Register | Description |
|---|---|
| CR1 | SPI Control Register 1 |
| CR2 | SPI Control Register 2 |
| BR | Baud Rate Register |
| SR | Status Register |
| DR | Data Register |

These registers are used for SPI configuration, clock programming, status monitoring and data handling.

## 7. SPI Communication Modes

The SPI Master supports all four standard SPI modes.

| SPI Mode | CPOL | CPHA |
|---|---:|---:|
| Mode 0 | 0 | 0 |
| Mode 1 | 0 | 
