# APB-Based SPI Master IP Core

<p align="center">
  <img src="https://img.shields.io/badge/HDL-Verilog-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Interface-AMBA%20APB-0E7490?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Protocol-SPI-6D28D9?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Simulation-ModelSim-green?style=for-the-badge"/>
</p>

## Project Overview

The **APB-Based SPI Master IP Core** is a Verilog HDL-based design that implements an SPI Master with an AMBA 3 APB slave interface.

The APB interface allows a processor or external controller to configure and control SPI communication through programmable registers.

## Key Features

- AMBA 3 APB slave interface.
- Five 8-bit programmable registers: CR1, CR2, BR, SR and DR.
- Programmable SCLK frequency divider from 2 to 2048.
- Supports all four SPI modes using CPOL and CPHA.
- Supports MSB-first and LSB-first data transmission.
- 8-bit MOSI and MISO data transfer.
- Run, Wait and Stop operating modes.
- Programmable slave select control.

## Block Diagram

<p align="center">
  <img src="images/SPI_Master_Top.png" width="85%" alt="SPI Master Top Level Block Diagram"/>
</p>

## Architecture

The design consists of the following RTL modules:

| Module | Description |
|---|---|
| `APB_slave.v` | APB slave interface and register access |
| `SPI_master.v` | Top-level SPI master controller |
| `baud_genrator.v` | Generates programmable SPI clock |
| `shift_reg_block.v` | Handles serial data shifting |
| `slave_select.v` | Controls slave selection |

## Register Configuration

| Register | Description |
|---|---|
| CR1 | SPI control configuration |
| CR2 | Additional control configuration |
| BR | Baud-rate configuration |
| SR | SPI status |
| DR | Data register |

Each register is 8 bits wide.

## SPI Communication

The SPI Master supports:

- SPI Mode 0
- SPI Mode 1
- SPI Mode 2
- SPI Mode 3

**Communication Signals:**
- SCLK – Serial Clock
- MOSI – Master Out Slave In
- MISO – Master In Slave Out
- SS – Slave Select

## Repository Structure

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
├── Simulation_Results/
│   ├── Baud-genrator.png
│   └── SPI_Master_Top.png
│
├── Lint_Reports/
│
├── Synthesis_Reports/
│
├── Documentation/
│
└── README.md
```

## Simulation and Verification

The design was simulated using **ModelSim**.

Simulation was used to verify:
- APB register read and write operations.
- SPI clock generation.
- Serial data transmission.
- CP
