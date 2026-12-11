---
comments: true
---

# Sanbot Elf Battery

The Sanbot Elf runs on a 4S Li-ion battery pack (16.8 V fully charged) which sits in a compartment at the back of the robot. The pack contains a TI BQ3055 battery manager, a 2-4 series Li-ion pack manager with an integrated fuel gauge, which reports the state of the battery over SMBus.

The battery is charged by the [power board](sanbot_elf_power_board.md), which also converts the battery voltage to the two 12 V supplies for the MCU boards. The SMBus lines of the battery are passed through the power board to the [MCU Down](sanbot_elf_mcu_down.md) board, so the robot can read out the battery status.

## Photos
![Battery compartment at the back of the Sanbot Elf](assets/sanbot_battery_compartment.jpg)
![Sanbot Elf battery pack connected to an ESP32 for readout](assets/sanbot_battery_esp32.jpg)

## Full specifications

|   |   |
|---|---|
| **Chemistry** | Li-ion |
| **Configuration** | 4S (4s10p)^[1] |
| **Nominal voltage** | 14.4 V^[2] |
| **Charge voltage** | 16.84 V (4.21 V/cell), set by the charger on the power board |
| **Capacity** | Unknown |
| **Battery manager** | TI BQ3055 (2-4S pack manager with fuel gauge) |
| **SMBus address** | 0x0B (7-bit) |
| **Housing** | Cells wrapped in Kapton and duct tape, no hard case |

[1]: The cell configuration of 10 cells in parallel has not been confirmed by opening the pack.

[2]: Calculated from the typical 3.6 V nominal cell voltage, not read from a label.

## Connectors

| **Connector** | **Type** | **Pinout** | **Goes to** |
|---|---|---|---|
| Power | Molex Mini-Fit Jr 2×5 | Pins 6-10 = +BATT, pins 1-5 = GND | J10 (BAT_IN) on the power board |
| SMBus | JST PH 1×3 | GND / SDA / SCL | J3 (BAT_SMBUS_IN) on the power board |

## Getting to the battery

The battery compartment at the back is closed with a single screw. To also get to the main and power board, remove the two screws holding the back cover and pull the cover off. It has locking tabs, so it takes some wiggling.

## Reading out the battery

The BQ3055 has no Arduino library of its own, but its newer sibling, the BQ40Z50, does: the [SparkFun BQ40Z50 library](https://github.com/sparkfun/SparkFun_BQ40Z50_Battery_Manager_Arduino_Library). The registers and the address are the same, so the library works with the Sanbot battery as well.

Connect an ESP32 (or any other 3.3 V microcontroller) to the SMBus connector of the battery, and run the readout sketch:

- [sanbot_battery_readout_script.ino](assets/sanbot_battery_readout_script.ino){:download}

The sketch prints the state of charge, pack voltage, current, temperature, the four cell voltages and the OperationStatus register (manufacturer access command 0x0054) every second.

Example output of a pack in the robot that came in for repair:

![Serial monitor output of the battery readout](assets/sanbot_elf_battery_serialmon.png)

|   |   |
|---|---|
| **State of charge** | 43 % |
| **Pack voltage** | 16030 mV |
| **Current** | 0 mA |
| **Temperature** | 17.65 °C |
| **Cell voltages** | 4129 / 4134 / 4143 / 3624 mV |
| **OperationStatus** | 0xE040 |

## Weak points / failure points

**Cell imbalance**

The battery in our robot shows a cell imbalance of more than 0.5 V (see the example output above, cell 4 is ~0.5 V lower than the others). This points to ageing cells. An imbalance like this puts extra stress on the weakest cell and speeds up its degradation, so replacing the pack is recommended for long-term use.

**No charge termination**

Charge termination, the safety timer and temperature sensing are all disabled in the charger on the power board. As long as the robot is docked, the pack is held at 16.84 V and only the BQ3055 in the pack protects it. See the [power board](sanbot_elf_power_board.md) page for details.

**Not charging**

If the robot does not charge, check the power board before replacing the battery. In our robot the cause was a shorted TVS diode on the adapter input of the power board, see the [repair blog post](../../../blog/posts/00_repairing_sanbot.md).
