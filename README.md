# Smart Substation Automation using PLC and SCADA

## Project Overview

A software-based industrial electrical substation automation
system integrating OpenPLC and Ignition Perspective SCADA
through Modbus TCP and OPC UA.

The project simulates a 415 V, 50 Hz three-phase electrical
distribution network with one main circuit breaker and three
outgoing feeders, incorporating supervisory control,
electrical parameter monitoring, protection interlocking,
selective fault isolation and system restoration.

## Technologies Used

- OpenPLC Editor and Runtime
- Ignition Perspective SCADA
- IEC 61131-3 Ladder Diagram (LD)
- Modbus TCP
- OPC UA
- Python/Jython scripting
- SVG-based electrical visualization

## System Architecture

OpenPLC Ladder Logic
        |
OpenPLC Runtime
        |
Modbus TCP (127.0.0.1:502)
        |
Ignition Modbus Driver and OPC UA Server
        |
SCADA Tags and Expression Bindings
        |
Ignition Perspective HMI

## Key Features

### PLC Control and Protection

- 45-rung ladder logic program
- Main and individual feeder breaker control
- Breaker latching and protection interlocking
- Automatic selective fault isolation
- Fault reset and breaker restoration
- Overvoltage and undervoltage monitoring
- Transformer overload and temperature monitoring

### SCADA Dashboard

- Dynamic electrical single-line diagram
- Eight interactive breaker control buttons
- Real-time simulated electrical measurements
- Animated breaker status and contact positions
- Dynamic protection alarm indication
- Bidirectional PLC-SCADA communication

### Electrical Monitoring

- Supply voltage
- Bus voltage
- Supply frequency
- Individual feeder currents
- Total current
- Power factor
- Active power
- Reactive power
- Apparent power
- Transformer temperature

## Electrical Calculations

For the balanced three-phase simulation:

- Apparent power: S = sqrt(3) x V x I / 1000 (kVA)
- Active power: P = S x PF (kW)
- Reactive power: Q = sqrt(S^2 - P^2) (kVAr)
- Total current: I = I1 + I2 + I3

Nominal supply voltage: 415 V
Nominal frequency: 50 Hz
Power factor: 0.9

## Simulation Results

| Parameter | Normal | Feeder 1 Fault | Recovery |
|---|---:|---:|---:|
| Bus Voltage (V) | 415 | 415 | 415 |
| Total Current (A) | 125.21 | 69.56 | 125.21 |
| Active Power (kW) | 81 | 45 | 81 |
| Feeder 1 Current (A) | 55.65 | 0 | 55.65 |
| Main Breaker | Closed | Closed | Closed |
| Feeder 1 | Closed | Open | Closed |
| Feeder 2 | Closed | Closed | Closed |
| Feeder 3 | Closed | Closed | Closed |
| Protection Alarm | Normal | Active | Normal |

The simulated feeder fault resulted in automatic isolation
of Feeder 1 while maintaining supply to the healthy feeders.
Following fault clearance and reset, normal operation was
successfully restored.

## SCADA Dashboard

### Normal Operation

![Normal Operation](05_Screenshots/normal_operation.png)

### Automatic Selective Fault Isolation

![Feeder Fault](05_Screenshots/feeder_fault.png)

## Repository Structure

- 01_PLC_Programs: OpenPLC source project
- 02_SCADA_Dashboard: Ignition project and OPC tags
- 05_Screenshots: Simulation and testing evidence

## Running the Simulation

1. Open the PLC project using OpenPLC Editor.
2. Configure and start OpenPLC Runtime.
3. Enable the local Modbus TCP server on port 502.
4. Configure the corresponding Modbus device in Ignition.
5. Import the SCADA project resources and OPC tags.
6. Verify communication and tag quality.
7. Open the Perspective dashboard and test breaker
   operations and simulated fault scenarios.

## Engineering Concepts Demonstrated

- Industrial automation and supervisory control
- PLC ladder logic and sequential control
- Electrical distribution system operation
- Circuit breaker interlocking
- Selective protection and fault isolation
- Industrial communication protocols
- HMI development and electrical visualization
- Three-phase power and load monitoring

## Project Scope

This project is an educational software simulation.
No physical PLC, circuit breaker or electrical substation
hardware was used. The protection logic is not intended
for deployment in a real electrical installation.

## Author

Anushka Yadav

Electrical and Electronics Engineering
