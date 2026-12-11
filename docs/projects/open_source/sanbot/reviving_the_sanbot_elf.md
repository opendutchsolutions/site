---
comments: true
---

# Reviving the Sanbot Elf

## Overview

![Block diagram of the Sanbot Elf showing the tablet, MCU Head and MCU Body boards and their peripherals](assets/sanbot_elf_full_block_diagram.png)

!!! note "Source"
    This block diagram was taken from [Igor Lirussi's thesis](https://amslaurea.unibo.it/id/eprint/19120/1/lirussi_igor_tesi.pdf) (University of Bologna). All credits for the diagram go to the author.

The Sanbot Elf is built around an Android tablet that is connected over USB to two control boards: the MCU Head board in the head and the MCU Body board in the body. The two MCU boards are also connected to each other over RS232. Each board drives the motors, LEDs and sensors in its part of the robot. The tablet itself handles the HD camera, the 3D camera, the microphones and WiFi.

Not shown in the diagram is the power board, which charges the battery and supplies 12 V to both MCU boards.

## Reverse engineered hardware

- [Tablet](sanbot_elf_tablet_hw.md): Allwinner A83T Android tablet, the brain of the robot
- [Power board](sanbot_elf_power_board.md): battery charger and the 12 V supplies for the MCU boards
- [Battery](sanbot_elf_battery.md): 4S Li-ion pack with a BQ3055 battery manager
- [MCU Head](sanbot_elf_mcu_head.md): head motors, eyes, ear LEDs, touch sensors and audio
- [MCU Down (Body)](sanbot_elf_mcu_down.md): wheel and arm motors, and most of the body sensors
