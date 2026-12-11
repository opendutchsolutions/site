---
comments: true
---

# Sanbot Elf MCU Head

The MCU Head board sits in the head of the robot. It is built around an STM32F103ZDT6 microcontroller, which drives the head pan & tilt motors, the RGB ear LEDs, the OLED eyes and reads the touch sensors and limit switches.

Besides the main MCU, the board also handles all the audio in the head: an FPGA is used for sound direction detection from the microphone array and an XFM10211 module takes care of noise reduction and keyword recognition. The board also contains a USB hub that connects the STM32 and the 3D camera to the tablet.

The board is powered from the 12 V Top MCU output of the [power board](sanbot_elf_power_board.md) and talks to the MCU Body board over RS232.

## Photos
![Photo of the Sanbot MCU Head board with annotated connectors](assets/mcu_head_board.png)

## Full specifications

|   |   |
|---|---|
| **Main MCU** | STM32F103ZDT6 (U7) |
| **FPGA** | U25, used for sound direction detection |
| **Voice module** | XFM10211, noise reduction + keyword recognition |
| **Zigbee** | SZ05-L-STD-2 module (U37) |
| **Flash** | External SPI flash connected to the main MCU (SPI1) |
| **USB** | On-board USB hub, connects the STM32 and the 3D camera to the tablet |
| **Power input** | 12 V (J1) |
| **Link to body** | RS232 (J20) to MCU Body |

## Connectors

| **Ref** | **Function** |
|---|---|
| J1 | 12 V power in |
| J2 | White LED |
| J5 | Left ear RGB LED |
| J6 | Right ear RGB LED |
| J10 | Not connected (projector?) |
| J11 | Eye OLEDs |
| J13 | Head pan motor |
| J14 | Head tilt motor |
| J17 | MCU UART |
| J18 | DS18B20 temperature sensor |
| J19 | HD camera power (head PCB) |
| J20 | RS232 to MCU Body |
| J21 | Tilt limit switch |
| J22 | Tilt sensor? |
| J23 | Pan limit switch |
| J24 | LED button |
| J36 | Mic out / sound in (3.5 mm jack) |
| J37 | 2× mic input |
| J39 | Left speaker |
| J40 | Left head speaker |
| J41 | Right speaker |
| J42 | Sub speaker |
| J43 | FPGA UART |
| J44 | FPGA JTAG |
| J45, J46, J47, J48 | Microphones |
| J49 | Not connected, 5 V out |
| J50 | Right head speaker |
| J51 | Head touch inputs |
| CON1 | STM32 USB device (to hub) |
| CON2 | USB to 3D camera |
| CON4 | 3D camera USB (to hub) |
| CON5 | STM32 SWD |

## Pinout

!!! note "Source"
    The pinout information in this section was retrieved from the [MCU Head README](https://github.com/Vidicon/sanbot_elf_hacking/blob/main/mcu_head/README.md) of the [sanbot_elf_hacking](https://github.com/Vidicon/sanbot_elf_hacking) project. All credits for figuring out these pins go to them.

**Power in (J1)**

!!! warning
    The connector is rotated 180° compared to the body PCB!

|   |   |   |   |
|---|---|---|---|
| Logic 12 V | Logic 12 V | Motor 12 V | Motor 12 V |
| GND | GND | GND | GND |

**USB enable**

The USB hub needs a low enable signal to work.

| **Item** | **Pin** | **Active** |
|---|---|---|
| USB port enable | PG1 | LOW |

**RGB LEDs (J5 & J6)**

| **Item** | **Red** | **Green** | **Blue** |
|---|---|---|---|
| Head left | PE8 | PE10 | PE12 |
| Head right | PD13 | PD14 | PD15 |

The LEDs are active low: pull a pin **low** to turn that color **on**. All pins high = white.

**Head pan & tilt motors (J13 & J14)**

| **Item** | **Encoder Ch1** | **Encoder Ch2** | **PWM** | **DIR** | **ENABLE** |
|---|---|---|---|---|---|
| Head pan | TIM3 CH1 (PC6) | TIM3 CH2 (PC7) | TIM8 CH4 (PC9) | PD12 | PE15 |
| Head tilt | TIM1 CH1 (PE9) | TIM1 CH2 (PE11) | TIM8 CH3 (PC8) | PD11 | PE14 |

| **Item** | **Limit pos/up** | **Limit neg/down** |
|---|---|---|
| Head pan | PF2 | PF3 |
| Head tilt | PF4 | PF5 |

**SPI flash**

SPI1, 8 bits, MSB first, 18 Mbit/s, CPOL low, CPHA 1st edge, no CRC, software NSS.

**OLED eyes (J11)**

Both eyes share the DC and reset lines, each eye has its own SPI bus and chip select.
SPI settings: transmit only, 8 bits, MSB first, 9 Mbit/s, CPOL low, CPHA 1st edge, no CRC, software NSS.

| **Signal** | **Left eye** | **Right eye** |
|---|---|---|
| SPI bus | SPI2 (SCK = PB13, MOSI = PB15) | SPI3 |
| Chip select | PB14 (OLED_L_CS) | PA15 (OLED_R_CS) |
| DC | PD6 (OLED_DC) | PD6 (OLED_DC) |
| Reset | PD5 (OLED_RESET) | PD5 (OLED_RESET) |
