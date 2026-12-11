---
comments: true
---

# Sanbot Elf MCU Down

The MCU Down board (ROBOT-MCU-DOWN, also called MCU Body) sits in the body of the robot. It drives the three wheel motors and the two arm motors, and reads almost all sensors in the body: distance and cliff sensors, PIR motion sensors, touch sensors, the IMU, the arm limit switches and the IR docking sensors.

The board has two microcontrollers. The main MCU is an STM32F2. A second, smaller STM32F103 counts the pulses of the five motor encoders and sends them to the main MCU over UART.

The board is powered from the 12 V Bottom MCU output of the [power board](sanbot_elf_power_board.md), talks to the [MCU Head](sanbot_elf_mcu_head.md) board over RS232 and supplies 5 V to the Android tablet.

## Photos
![Photo of the Sanbot MCU Down board with annotated connectors](assets/mcu_body_board.png)

## Full specifications

|   |   |
|---|---|
| **Name** | ROBOT-MCU-DOWN |
| **Main MCU** | STM32F2 |
| **Encoder MCU** | STM32F103, counts the pulses of the 5 motor encoders |
| **Motors** | 3 × base (left, center, right), 2 × arm (left, right) |
| **IMU** | External board with LSM6DSL (gyroscope + accelerometer) and LSM303AH (magnetometer + accelerometer) |
| **Power input** | 12 V (J1) |
| **Power output** | 5 V for the Android tablet (J6), 5 V out (J2) |
| **Link to head** | RS232 (J48) to MCU Head |
| **USB** | USB device (J50) |

## Connectors

| **Ref** | **Function** |
|---|---|
| J1 | 12 V power in |
| J2 | 5 V out |
| J6 | 5 V for the Android tablet |
| J8 | Motor left |
| J9 | Motor center |
| J10 | Motor right |
| J14 | Motor arm left |
| J15 | Motor arm right |
| J18 | 4× distance sensors front left |
| J19 | 2× distance sensors arm left |
| J21 | Distance sensor mid front center |
| J22 | 2× cliff sensors |
| J24 | Distance sensor mid front right |
| J25 | 2× distance sensors arm right |
| J26 | 4× distance sensors front right |
| J28 | Distance sensor mid front left |
| J29 | 2× limit switch arm left |
| J32 | 2× limit switch arm right |
| J33, J34, J36, J37, J39, J42 | 6× capacitive touch inputs |
| J35 | PIR sensor front |
| J44 | PIR sensor back |
| J45 | I2C gyroscope (IMU board) |
| J46 | I2C to battery / power board |
| J47 | IR docking sensor front |
| J48 | RS232 to MCU Head |
| J49 | IR docking sensor back |
| J50 | USB device |
| J51 | RGB LED base |
| J52 | RGB LED left arm |
| J53 | RGB LED right arm |

Five more connectors on the board are not connected.

## Pinout

!!! note "Source"
    The pinout information in this section was retrieved from the [MCU Body README](https://github.com/Vidicon/sanbot_elf_hacking/blob/main/mcu_body/README.md) of the [sanbot_elf_hacking](https://github.com/Vidicon/sanbot_elf_hacking) project. All credits for figuring out these pins go to them.

**Power in (J1)**

|   |   |   |   |
|---|---|---|---|
| GND | GND | GND | GND |
| Logic 12 V | Logic 12 V | Motor 12 V | Motor 12 V |

**Motors (J8, J9, J10, J14, J15)**

| **Motor** | **1: Encoder A** | **2: Enable** | **3: PWM** | **4: Encoder B** | **5: Dir** | **6: GND** | **7: 12 V** | **Timer** |
|---|---|---|---|---|---|---|---|---|
| Left | - | PF2 | PB15 | - | PF3 | - | - | TIM12 CH2 |
| Center | - | PF0 | PF7 | - | PF1 | - | - | TIM11 CH1 |
| Right | - | PF4 | PB14 | - | PF5 | - | - | TIM12 CH1 |
| Left arm | - | PE2 | PE5 | - | PE1 | - | - | TIM9 CH1 |
| Right arm | - | PE4 | PE6 | - | PE3 | - | - | TIM9 CH2 |

- All motors have an internal speed controller, the PWM signal is the speed setpoint.
- The PWM is inverted: 100% duty = stop, 50% = half speed, 0% = full speed.
- PWM timers run at 1 MHz (16 MHz with prescaler 16) with a period of 100 counts, so 10 kHz.
- Enable is active high (3.3 V). When it is low the motor is braked and feels locked, so in the new firmware this pin is called **Brake**.
- The left arm motor runs in the opposite direction of the right arm motor.
- The encoders are not read by the main MCU, but by the encoder MCU (see below).

**Encoder counter**

The STM32F103 counts the pulses from the 5 encoders. When an encoder changes, it sends a message to the main STM32F2 over UART (115200 8N1, only TX from the STM32F103). The maximum update rate is ~17 Hz. Each message contains the pulses counted since the last message, not the total count.

| **Byte** | **Meaning** |
|---|---|
| 0-3 | Fixed (?) or not relevant: `0xFF 0x01 0x01 0x00` |
| 4, 6, 8, 10, 12 | Delta count since the last message |
| 5, 7, 9, 11, 13 | Sign of the delta: `0x80` = negative, `0x00` = positive |
| 14 | Probably a CRC (algorithm not investigated) |

**Limit switches arms (J29, J32)**

| **Connector** | **Pin 1 (white)** | **Pin 2** | **Pin 3** | **Pin 4** | **Pin 5** |
|---|---|---|---|---|---|
| Left (J29) | Arm full up (PG11) | 1.1 V | Arm full back (PG10) | 1.1 V | GND |
| Right (J32) | Arm full back (PG0) | 1.1 V | Arm full up (PG1) | 1.1 V | GND |

**RGB LEDs (J51, J52, J53)**

| **LED** | **1: GND** | **2: Red** | **3: Green** | **4: Blue** |
|---|---|---|---|---|
| Left arm | - | PH13 | PH14 | PH15 |
| Right arm | - | PD10 | PD14 | PD15 |
| Base | - | PG12 | PG13 | PG15 |

The LEDs are active low: pull a pin **low** to turn that color **on**.

**Touch sensors (J33, J34, J36, J37, J39, J42)**

Each connector has pin 1 = GND and pin 2 = sense. Touch inputs on the STM32F2:

| **Touch0** | **Touch1** | **Touch2** | **Touch3** | **Touch4** | **Touch5** | **Touch6** | **Touch7** |
|---|---|---|---|---|---|---|---|
| PE7 | PE8 | PE9 | PE10 | PE12 | PE13 | PE14 | PE15 |

**PIR sensors (J35, J44)**

| **Sensor** | **1: Motion** | **2: GND** | **3: 5 V** |
|---|---|---|---|
| Front (J35) | PG8 | - | - |
| Back (J44) | PG7 | - | - |

**Distance sensors**

The distance sensors are Sharp [GP2Y0E03](https://nl.mouser.com/ProductDetail/Sharp-Microelectronics/GP2Y0E03?qs=2FIyTMJ0hNk7Anrxo3D7Gw%3D%3D) I2C sensors. All sensors on one connector share 3.3 V, GND, SCL and SDA, and each sensor has its own enable line. After setting the enable line high, wait >500 µs before reading the distance over I2C. The sensor I2C lines are not connected to an I2C peripheral of the STM32, so a software (bit-banged) I2C is needed.

| **Connector** | **SCL** | **SDA** | **EN1** | **EN2** | **EN3** | **EN4** | **EN5** | **EN6** | **EN7** |
|---|---|---|---|---|---|---|---|---|---|
| J18 front left (13 pins) | PB8 | PB9 | PI4 | PI5 | PI6 | PI7 | - | - | - |
| J26 front right (14 pins) | PC0 | PC1 | PC2 | PC3 | PA1 | PA2 | - | - | - |
| J22 cliff (2 front sensors) | PC4 | PC5 | PB1 | PB0 | - | - | - | - | - |
| J19 arm (12 pins) | PD7 | PD6 | PD5 | PD4 | PD3 | PD2 | PD1 | PD0 | PC12 |

- J18, J26 and J22 pinout: 1 = 3.3 V, 2 = SCL, 3 = GND, 4 = SDA, 5 = GND, 6+ = EN1, EN2, ..., remaining pins not connected.
- J19 pinout: 1 = 3.3 V, 2 = SCL, 3 = GND, 4 = SDA, 5 = GND, 6-12 = EN1-EN7. It is not yet clear how its 7 enable lines map to the sensors in the arms.

**Distance sensors mid front (J21, J24, J28)**

| **Connector** | **1: 3.3 V** | **2: CLK** | **3: 3.3 V** | **4: CS** | **5: GND** | **6: Data** |
|---|---|---|---|---|---|---|
| J21 | - | PI0 | - | PI2 | - | PI1 |
| J24 | - | PI0 | - | PI3 | - | PI1 |
| J28 | - | PI0 | - | PA15 | - | PI1 |

CLK and Data of the three connectors are wired in parallel, each through a 22 Ω resistor, with 2.2 kΩ pull-ups to 3.3 V. The clock runs at ~121 kHz.

**IMU board (J45)**

Pin 1 (3.3 V) is the westmost pin.

| **1** | **2** | **3** | **4** | **5** | **6** |
|---|---|---|---|---|---|
| 3.3 V | GND | SDA | SCL | INT_GYRO | INT_MAG |

| **IC** | **Sensor** | **Write addr** | **Read addr** | **Used for** |
|---|---|---|---|---|
| LSM6DSL | 3D accelerometer + 3D gyroscope | 0xD4 | 0xD5 | Linear and angular rate |
| LSM303AH | Magnetometer | 0x3C | 0x3D | Compass X, Y, Z |
| LSM303AH | Accelerometer | 0x3A | 0x3B | Not used? |

LSM6DSL registers:

| **Register** | **Name** | **Meaning** |
|---|---|---|
| 0x1E | STATUS_REG | Status |
| 0x22 / 0x23 | OUTX_L_G / OUTX_H_G | Angular rate pitch (low / high byte) |
| 0x24 / 0x25 | OUTY_L_G / OUTY_H_G | Angular rate roll (low / high byte) |
| 0x26 / 0x27 | OUTZ_L_G / OUTZ_H_G | Angular rate yaw (low / high byte) |
| 0x28 / 0x29 | OUTX_L_XL / OUTX_H_XL | Linear acceleration X (low / high byte) |
| 0x2A / 0x2B | OUTY_L_XL / OUTY_H_XL | Linear acceleration Y (low / high byte) |
| 0x2C / 0x2D | OUTZ_L_XL / OUTZ_H_XL | Linear acceleration Z (low / high byte) |

LSM303AH magnetometer registers:

| **Register** | **Name** | **Meaning** |
|---|---|---|
| 0x68 / 0x69 | OUTX_L_REG_M / OUTX_H_REG_M | X magnetic data (low / high byte) |
| 0x6A / 0x6B | OUTY_L_REG_M / OUTY_H_REG_M | Y magnetic data (low / high byte) |
| 0x6C / 0x6D | OUTZ_L_REG_M / OUTZ_H_REG_M | Z magnetic data (low / high byte) |

The interrupt lines trigger when a configured threshold is exceeded; when polling they are probably not needed. Configuration used so far: CFG_REG_A_M (0x60) = `0b00000000`, offset registers 0x45-0x4A = 0, and CFG_REG_B_M (0x61) = `0b00000111` to enable continuous automatic offset cancellation (OFFSET_CANC and SET_FREQ bits).

**Battery + charger (J46)**

| **1** | **2** | **3** | **4** | **5** |
|---|---|---|---|---|
| SCL | SDA | GND? | Charging complete? | Charger inserted |

- The cable goes to J9 on the [power board](sanbot_elf_power_board.md), which passes SCL/SDA/GND straight through to the battery BMS (TI BQ3055).
- Charging complete is pulled to GND when the battery is full.
- The charging line is pulled to GND during charging, and is at 3.3 V when not charging.

**IR docking sensors (J47, J49)**

| **1** | **2** | **3** | **4** | **5** |
|---|---|---|---|---|
| IN_R | IN_M | IN_L | GND | 3.3 V |

Each sensor has 3 IR receivers. The dock transmits IR light, and based on which receiver sees it the heading to the dock can be determined. The middle receiver only sees through a small slit.
