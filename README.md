
# Smart Substation Automation using PLC & SCADA

An industrial electrical substation automation simulation integrating OpenPLC, Ignition Perspective SCADA, Modbus TCP and OPC UA for supervisory control, electrical monitoring, automatic fault isolation and system restoration.

## Project Overview

This project simulates a 415 V, 50 Hz three-phase electrical distribution substation consisting of one main circuit breaker and three outgoing feeders.

The system integrates PLC-based control and protection logic with an interactive SCADA dashboard, demonstrating industrial automation, electrical distribution, protection interlocking and bidirectional industrial communication.

## Technologies Used

| Technology | Application |
|---|---|
| OpenPLC Editor | PLC programming |
| OpenPLC Runtime | Ladder logic execution |
| Ignition Perspective | SCADA and HMI development |
| IEC 61131-3 Ladder Diagram | Control and protection logic |
| Modbus TCP | Industrial communication |
| OPC UA | Data acquisition and tag integration |
| Python/Jython | SCADA control scripting |
| SVG | Dynamic electrical visualization |

## SCADA Dashboard

### Normal Operation

All four circuit breakers are closed, supplying power to the three outgoing feeders.

![Normal Operation](normal_operation.png)

### Automatic Selective Fault Isolation

During a simulated Feeder 1 fault, the PLC automatically opens the affected feeder breaker while maintaining supply to the remaining healthy feeders.

![Feeder Fault](feeder_fault.png)

## System Architecture

```mermaid
flowchart TD
    A[Simulated Electrical Substation] --> B[OpenPLC Ladder Logic]
    B --> C[OpenPLC Runtime]
    C <-->|Modbus TCP - Port 502| D[Ignition Modbus Driver]
    D <--> E[OPC UA Server and Tags]
    E <--> F[Ignition Perspective SCADA]
    F --> G[Electrical Monitoring]
    F --> H[Breaker Controls]
    F --> I[Protection Alarm Indication]
```

## Electrical System Configuration

| Parameter | Specification |
|---|---|
| Supply voltage | 415 V |
| Frequency | 50 Hz |
| Supply type | Three-phase AC |
| Main circuit breakers | 1 |
| Outgoing feeders | 3 |
| Power factor | 0.9 |
| Normal simulated load | 81 kW |
| PLC ladder rungs | 45 |
| SCADA control buttons | 8 |

## Key Features

### PLC Control and Protection

- 45-rung PLC ladder logic program
- Main and individual feeder breaker control
- Breaker latching and holding logic
- Protection interlocking
- Automatic fault tripping
- Selective feeder fault isolation
- Fault reset and breaker restoration
- Overvoltage and undervoltage monitoring
- Transformer overload monitoring
- Transformer temperature monitoring

### SCADA and HMI

- Interactive electrical single-line diagram
- Dynamic circuit breaker animation
- Eight supervisory breaker control buttons
- Live simulated electrical parameter monitoring
- Dynamic protection alarm indication
- Expression-based component bindings
- Python/Jython-based command scripting
- Bidirectional PLC-SCADA communication

### Electrical Parameter Monitoring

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

The PLC implements electrical calculations based on a balanced three-phase distribution model.

### Apparent Power

$$
S = \frac{\sqrt{3}V_LI_L}{1000}
$$

### Active Power

$$
P = S \times PF
$$

### Reactive Power

$$
Q = \sqrt{S^2-P^2}
$$

### Total Current

$$
I_{total}=I_1+I_2+I_3
$$

Where:

- V = Line voltage (V)
- I = Line current (A)
- PF = Power factor
- P = Active power (kW)
- Q = Reactive power (kVAr)
- S = Apparent power (kVA)

The feeder current summation assumes the common power factor used in the simulation.

## Industrial Communication

The OpenPLC Runtime communicates with Ignition through a local Modbus TCP connection.

| Parameter | Configuration |
|---|---|
| Communication protocol | Modbus TCP |
| Host | 127.0.0.1 |
| Port | 502 |
| Boolean memory | %MX |
| Analog memory | %MD |
| Boolean mapping | 32 coils |
| Analog mapping | 24 holding registers |
| Floating-point word order | High word first |
| Data integration | OPC UA |

![PLC SCADA Communication](PLC_SCADA_Modbus_Connection.png)

## Simulation and Validation Results

### Selective Fault Isolation Test

| Parameter | Normal Operation | Feeder 1 Fault | After Recovery |
|---|---:|---:|---:|
| Bus Voltage (V) | 415 | 415 | 415 |
| Total Current (A) | 125.21 | 69.56 | 125.21 |
| Active Power (kW) | 81.00 | 45.00 | 81.00 |
| Feeder 1 Current (A) | 55.65 | 0 | 55.65 |
| Main Breaker | Closed | Closed | Closed |
| Feeder 1 | Closed | Open | Closed |
| Feeder 2 | Closed | Closed | Closed |
| Feeder 3 | Closed | Closed | Closed |
| Protection Alarm | Normal | Active | Normal |

### Results Analysis

- The affected feeder was automatically isolated.
- The main breaker and healthy feeders remained operational.
- Bus voltage remained at 415 V.
- Active power decreased from 81 kW to 45 kW.
- A simulated load of 45 kW remained supplied during the fault.
- Normal operation was restored following fault clearance, reset and breaker reclosing.

These results demonstrate selective fault isolation and continuity of supply to healthy feeders within the simulated electrical network.

## PLC Protection Testing

### Normal Operation

![PLC Normal Operation](01_Normal_Operation.png)

### Automatic Fault Trip

![Automatic Fault Trip](02_Automatic_Fault_Trip.png)

### Protection Interlocking

![Protection Interlock](03_Protection_Interlock.png)

### Fault Reset

![Fault Reset](04_Fault_Reset.png)

### Breaker Restoration

![Breaker Reclosed](05_Breaker_Reclosed.png)

## Functional Test Summary

| Test | Result |
|---|---|
| Main breaker closing | Passed |
| Main breaker opening | Passed |
| Individual feeder closing | Passed |
| Individual feeder opening | Passed |
| PLC-SCADA communication | Passed |
| Dynamic breaker visualization | Passed |
| Electrical load monitoring | Passed |
| Feeder 1 automatic fault isolation | Passed |
| Protection alarm indication | Passed |
| Feeder 1 fault reset and recovery | Passed |

## Repository Structure

The repository includes the following project resources:

- OpenPLC ladder logic source project
- Ignition Perspective project resource archive
- OPC tag configuration
- PLC protection testing screenshots
- SCADA dashboard screenshots
- Industrial communication evidence
- Technical documentation

## Running the Simulation

1. Install OpenPLC Editor and OpenPLC Runtime.
2. Open the Smart_Substation_PLC project.
3. Configure and start the PLC runtime.
4. Enable the local Modbus TCP server on port 502.
5. Install and configure Ignition.
6. Create the corresponding Modbus device connection.
7. Import the Ignition project resources.
8. Import the OPC tag configuration.
9. Verify communication and tag quality.
10. Launch the Perspective dashboard.
11. Test breaker operations and simulated fault conditions.

## Engineering Concepts Demonstrated

- Industrial automation
- PLC programming
- SCADA and HMI development
- Electrical power distribution
- Circuit breaker control
- Protection interlocking
- Selective fault isolation
- Fault latching and restoration
- Industrial communication protocols
- Electrical power calculations
- Real-time simulated system monitoring
- System integration and functional validation

## Industrial Relevance

The project demonstrates foundational engineering concepts applicable to:

- Electrical substation automation
- Industrial power distribution
- Manufacturing plant automation
- Electrical protection and control
- Industrial energy monitoring
- PLC and SCADA engineering
- Smart grid monitoring

## Project Scope and Limitations

This project is an educational software-based simulation. No physical PLC, circuit breaker, protective relay or electrical substation hardware was used.

The demonstrated protection logic is not certified or intended for deployment in a real electrical installation. Hardware validation, communication failure handling, cybersecurity assessment and protection coordination studies would be required for practical deployment.

## Author

**Anushka Yadav**

Electrical and Electronics Engineering

Independent Engineering Project | December 2026


