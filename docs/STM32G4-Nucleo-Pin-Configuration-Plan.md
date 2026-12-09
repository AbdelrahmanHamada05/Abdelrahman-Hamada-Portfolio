# STM32G4 Nucleo Pin-Configuration Plan

**Prepared by:** Abdelrahman Hamada  
**Project context:** Cairo University Eco-Racing Team (CUERT) embedded vehicle-control architecture  
**Target board assumption:** NUCLEO-G431RB using STM32G431RBT6 on the MB1367 Nucleo-64 platform

## Overview

Prepared a hardware-aware pin and peripheral allocation plan for the CUERT sensing and actuating architecture. The planning work organizes the MCU resources around the functions of each node, connects interface requirements to the component inventory, and records the checks that must be completed before a candidate allocation is treated as final.

The document is an engineering proposal, not a released wiring specification.

## System partition

- **Sensing node:** acquire and validate sensor measurements, then publish measurements and status over CAN to the vehicle's higher-level controller and actuator node.
- **Actuating node:** receive commands and sensor feedback over CAN, apply control and safety logic, and interface with the actuator drivers.

The plan treats the sensing and actuating functions as separate STM32G4 Nucleo targets.

## Peripheral allocation covered

The proposed resource map considers:

| Resource / interface | Planned use |
|---|---|
| SPI | High-rate IMU communication |
| I²C | Shared addressed sensor bus |
| USART | GNSS serial data and a separate wireless telemetry interface |
| FDCAN | Communication between the sensing node, Jetson, and actuating node through external CAN transceivers |
| Timer encoder mode | Quadrature encoder measurement |
| Timer input capture | Pulse timing / wheel-speed measurement |
| Timer PWM and GPIO | Actuator-driver control interfaces on the actuating node |
| ADC | Analog sensor acquisition |
| EXTI / GPIO | Data-ready, index, status, and discrete input signals |

The associated project planning workbook also includes connector and module pinout references, a CAN message summary, and an initial RTOS sampling/task plan.

## Engineering checks included

The planning document records items that need confirmation before hardware integration:

- Exact Nucleo board, MCU marking, package, and board revision.
- Alternate-function availability and timer/channel conflicts.
- Nucleo connector routing, solder bridges, and expansion-board jumper configuration.
- Sensor and module electrical levels, supply rails, and signal conditioning.
- External CAN transceiver requirements.
- Differential encoder interface requirements.
- Sensor model variants and unresolved component/interface details.

## Status and limitations

The pin assignments are **provisional candidates**. The workbook explicitly calls for checking the exact board/package, connector routing, jumpers, wiring, and alternate functions in STM32CubeMX before releasing the map for hardware use.

This portfolio summary describes the planning and resource-allocation work. It does not claim that every proposed connection has been wired, energized, or validated on the vehicle.

## Full planning workbook

[Open the STM32G4 Nucleo pin-configuration workbook in Google Sheets](https://docs.google.com/spreadsheets/d/1Q8lrIdIIrETI6ns2jyzbYoYIYlYsi3h1KrwL7fBuNZo/edit?usp=sharing).

The linked sheet is the detailed planning workbook; review its provisional status and unresolved verification notes before treating candidate pins as released wiring.

## Related CUERT firmware repositories

- [STM32G431 Embedded Sensing Node](https://github.com/CUERT-dev/EmbeddedSensingNode)
- [ESP32 Sensing Node](https://github.com/CUERT-dev/ESP32-Sensing-Node)
- [CUERT GitHub organization](https://github.com/CUERT-dev)
