# Capstone-Project
FPGA-based server-room environmental monitoring framework using the PYNQ-Z2 Zynq-7000 platform, AXI GPIO interfacing, Verilog RTL, and LSTM-based thermal-hazard prediction.
# FPGA-Embedded Server Room Monitoring System

An FPGA-embedded monitoring framework for Information Technology (IT) server-room management using the **PYNQ-Z2 development board** based on the Xilinx Zynq-7000 System-on-Chip (SoC).

## Overview

This project explores the integration of FPGA-based hardware interfacing, embedded monitoring, remote supervision, and LSTM-based thermal-hazard prediction.

The architecture combines the ARM Processing System (PS) with the FPGA Programmable Logic (PL). The PS manages software execution and monitoring operations, while the PL provides hardware interfacing through AXI-based peripherals.

The predictive model analyzes historical server-inlet temperature measurements to identify potential thermal-hazard conditions.

## Objectives

- Develop an FPGA-based embedded monitoring architecture.
- Establish communication between the Processing System and Programmable Logic.
- Configure AXI GPIO for hardware input/output operations.
- Demonstrate hardware control using Python and PYNQ.
- Explore LSTM-based thermal-hazard prediction using historical temperature data.
- Provide a foundation for remote server-room monitoring.

## Hardware and Software Requirements

### Hardware

- PYNQ-Z2 development board
- Computer with Xilinx Vivado installed
- USB cable for board programming and communication

### Software and Tools

- Xilinx Vivado
- PYNQ framework
- Python 3
- Verilog HDL
- Vivado IP Integrator

## System Architecture

The proposed architecture uses the following components:

1. **Zynq-7000 Processing System:** Executes software-based monitoring and data-processing operations.
2. **Programmable Logic:** Provides FPGA-based hardware interfacing.
3. **AXI Interconnect:** Establishes communication between the Processing System and AXI peripherals.
4. **AXI GPIO:** Provides general-purpose hardware input/output operations.
5. **PYNQ Python Interface:** Allows software interaction with programmable hardware.
6. **LSTM Prediction Model:** Analyzes historical temperature patterns for thermal-hazard prediction.

### Architecture Flow

```text
        PYNQ-Z2 DEVELOPMENT BOARD
                    |
             ZYNQ-7000 SoC
                    |
          ---------------------
          |                   |
     Processing System   Programmable Logic
          |                   |
      Python / PYNQ       AXI GPIO
          |                   |
          ------ AXI ----------
                    |
             Hardware I/O

       Historical Temperature Data
                    |
             Feature Extraction
                    |
               LSTM Model
                    |
          Thermal-Hazard Prediction
```

## LSTM Model Architecture

The paper describes an LSTM-based model developed using the Marconi A2 server-inlet temperature dataset.

### Dataset

- Dataset: Marconi A2
- Number of computing nodes: 3,312
- Measurement interval: 10 minutes
- Evaluation period: November–December

### Input Features

The model uses five causally derived relative features:

1. 24-hour mean temperature deviation.
2. 24-hour maximum temperature deviation.
3. 7-day percentile deviation.
4. 2-hour temperature slope.
5. Anomalous-node fraction.

### Neural Network Configuration

| Layer | Configuration |
|---|---|
| Input sequence | 36 time steps |
| Input features | 5 |
| LSTM hidden units | 32 |
| Dense layer | 8 neurons |
| Output | Thermal-hazard prediction |

**Important:** The
