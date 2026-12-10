# Sanbot Elf Power Board

The Sanbot Power board (V3.0) is the board in the robot responsible for charging and regulating the incoming 16.8v (4s10p Li-ion) pack to two regulated 12v outputs. This is done using a TI BQ24610 battery charger IC and two TI LM25116 synchronous buck converters.

The 12v regulated outputs connect to the big mainboard on the backside of the robot and the smaller board in the middle of the robot that controls the electronics in the Head of the robot.

The power switch is connected to the connector called POWER_SW, which literally switches the Battery output to the input of the voltage converters. This is done directly without a mosfet switch or a soft-latch. Instead they rely on the soft-start circuit of the dc-dc converters to prevent huge power transients. However, the 680 µF bulk capacitor on the converter input is connected directly to the battery, so the turn-on surge is only limited by wiring and battery resistance (an estimated 100+ A for tens of microseconds).

## Photos
![Photo of the Sanbot Power Board from the front](assets/sanbot_robot_power_board_front.JPG)
![Photo of the Sanbot Power Board from the back](assets/sanbot_robot_power_board_back.png)

## Full specifications

**General**

|   |   |
|---|---|
| **Name** | ROBOT-POWER-V3 |
| **Board size** | 120 × 90 mm, 4 × M3 mounting holes |
| **Function** | Adapter input, 4S Li-ion charger with power path, two 12 V buck outputs |
| **Main ICs** | 1 × TI BQ24610 (charger), 2 × TI LM25116 (buck controllers) |

**Input (adapter)**

|   |   |
|---|---|
| **Connectors** | J2, J4: Molex KK 396, 2-pin, wired in parallel |
| **Recommended adapter** | 19 V |
| **Max continuous input** | 22 V (max. standoff voltage of the SMCJ22CA TVS diode) |
| **Input fuse** | 7.0 A hold, 30 V, resettable PTC (JK30-700) |
| **Input current limit** | 4.49 A^[1] |
| **Reverse/blocking FETs** | 2 × SI4401DY P-ch, back to back (ACFET/RBFET) |
| **Input bulk capacitor** | 680 µF 50 V |

**Battery charger (BQ24610)**

|   |   |
|---|---|
| **Chemistry** | Li-ion, 4S |
| **Charge voltage** | 16.84 V (4.21 V/cell)^[2] |
| **Charge voltage trim** | VR1, not populated^[3] |
| **Fast-charge current** | 3.51 A^[4] |
| **Pre-charge current** | 163 mA |
| **Switching frequency** | 600 kHz (fixed) |
| **Power stage** | 2 × CMS8447B-VB (40 V N-ch, SO-8), 6.8 µH inductor |
| **Battery FET** | AOD4185 (P-ch, -40 V, DPAK), power path from battery to system |
| **Temperature sensing** | Disabled, TS pin fixed at VREF/2 (no thermistor) |
| **Termination / safety timer** | Disabled (TTC tied to GND) |
| **Battery connector** | J10 Molex Mini-Fit Jr 2×5: pins 6-10 = +BATT, pins 1-5 = GND |
| **Battery SMBus** | J3 JST PH 3-pin (GND/SDA/SCL), passed straight through to J9 |

**Power switch**

|   |   |
|---|---|
| **Connector** | J1 Molex Mini-Fit Jr 2×2 |
| **Function** | Connects system power (pins 2, 4) to the input of the buck converters (pins 1, 3) |

**12 V outputs (2 × LM25116 synchronous buck)**

|   | **Top MCU** | **Bottom MCU** |
|---|---|---|
| **Output voltage** | 12.05 V^[5] | 12.05 V |
| **Connector** | J8 Mini-Fit Jr 2×4 | J7 Mini-Fit Jr 2×4 |
| **Pinout** | pins 5-8 = 12 V, pins 1-4 = GND | pins 5-8 = 12 V, pins 1-4 = GND |
| **MOSFETs** | 2 × SSD30N03J (30 V, 30 A, DPAK) | 2 × SSD30N03J |
| **Inductor** | 6.8 µH, 12.5 × 12.5 mm shielded | 6.8 µH, 12.5 × 12.5 mm shielded |
| **Current sense** | 3 mΩ (2512), low side | 3 mΩ (2512), low side |
| **Switching frequency** | ~270 kHz | ~270 kHz |
| **Input UVLO** | ~10.2 V | ~10.2 V |
| **Output capacitors** | 2200 µF 25 V + 2.2 µF | 2200 µF 25 V + 2.2 µF |

**Status and I/O**

|   |   |
|---|---|
| **J9 (JST PH 5-pin)** | 1 = SCL, 2 = SDA, 3 = GND, 4 = STAT1 (charging), 5 = PG (adapter good) |
| **LEDs** | D3 = charging (STAT1), D4 = power good |

[1]: ACSET divider 100k/37.4k from VREF (3.3 V) over a 10 mΩ input sense resistor: I = V<sub>ACSET</sub> / (20 × R<sub>sense</sub>)

[2]: V<sub>BAT</sub> = 2.1 V × (1 + (22k + 680k) / 100k)

[3]: VR1 sits in parallel with the 22k resistor in the feedback divider, so it can be used to trim the charge voltage. It is not populated on the stock board.

[4]: ISET1 divider 100k/27k from VREF (3.3 V) over a 10 mΩ battery sense resistor: I = V<sub>ISET1</sub> / (20 × R<sub>sense</sub>)

[5]: V<sub>OUT</sub> = 1.215 V × (1 + 10.7k / 1.2k)

## Connectors

| **Ref** | **Name** | **Type** | **Pitch** |
|---|---|---|---|
| J1 | POWER_SW | Molex Mini-Fit Jr 2×2 | 4.20 mm |
| J2, J4 | POWER_IN | Molex KK 396 1×2 | 3.96 mm |
| J3 | BAT_SMBUS_IN | JST PH 1×3 | 2.00 mm |
| J7 | POWER_OUT_BOT_MCU | Molex Mini-Fit Jr 2×4 | 4.20 mm |
| J8 | POWER_OUT_TOP_MCU | Molex Mini-Fit Jr 2×4 | 4.20 mm |
| J9 | STA1 | JST PH 1×5 | 2.00 mm |
| J10 | BAT_IN | Molex Mini-Fit Jr 2×5 | 4.20 mm |

## Weak points / failure points

**TVS diode (D1, SMCJ22CA)**

So far the only part I had to replace is the TVS diode on the adapter input. It sits directly across the POWER_IN connectors, before the PTC fuse, so it takes every spike coming in from the charger or the charging dock.

The SMCJ22CA has a standoff voltage of 22 V and starts conducting at 24.4 V (min). That leaves only ~3 V of headroom above a 19 V adapter, so hot-plugging, contact bounce on the dock, or an adapter that overshoots or idles high can push it into conduction. When it fails, it fails short: the PTC trips and the board stops charging, while the robot still runs fine on battery.

Replacement: SMCJ22CA (bidirectional, SMC / DO-214AB package). If it keeps failing, measure the no-load voltage of your adapter or dock first.

**Other possible weak points (not seen failing yet)**

- **Power switch contacts:** the turn-on surge into the 680 µF input capacitor (see above) runs through the switch every time, which wears the contacts.
- **Battery ageing:** charge termination, the safety timer and temperature sensing are all disabled. The charger holds the pack at 16.84 V for as long as the robot is docked, and relies on the battery's own BMS for protection.
- **Electrolytic capacitors:** the input and output electrolytics sit close to the heatsinks and inductors, so they run warm and will dry out over time.

## KiCad files

A reverse-engineered KiCad schematic and PCB of the board are available.

Please note that the schematic is around 95% complete and was mostly figured out by beeping the board out manually.
So the capacitor value's for the ceramics might be guessed and some DNP/caps are missing in the schematic.

The most crucial things are in there and probably correct though. But when trying to alter the circuit, and you're not sure
if the value thats listed is okay, ask LLM with the datasheet of the ic for help or seek contact with us.

- [SanBot_Robot_Power_V3.kicad_sch](assets/SanBot_Robot_Power_V3.kicad_sch)
- [SanBot_Robot_Power_V3.kicad_pcb](assets/SanBot_Robot_Power_V3.kicad_pcb)
