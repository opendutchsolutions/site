# Sanbot Elf Tablet

The Sanbot Elf contains a tablet which runs Android 6 (or on some non-updated models Android 4.4 KitKat). The tablet is responsible for interacting with the user and the various control boards inside the Robot over USB. 

The tablet runs on an Allwinner A83T octa-core processor with SGX544MP1 GPU, 2GB RAM and 16GB eMMC Flash. 

## Full specifications
|   |   |
|---|---|
| **Manufacturer** | Qihan |
| **Name** | BA83T-QH106 |
| **Revisions** | v1.1A^[1] & v1.2A^[2] |
| **SOC** | Allwinner A83T octa-core @ 1.2 GHz (can be overclocked to 1.8GHz) |
| **GPU**   | Imagination PowerVR SGX544MP1  |
| **WiFi + Bluetooth** | AP6663 (BCM4330) 2.4GHz + 5GHz^[3] AC + Bluetooth 4.0 Module|
| **USB** | 1x USB2.0-Host@480Mbps (USB-A) + 1x USB-OTG@480Mbps (MicroUSB) |
| **Audio** | 3.5mm Jack and speaker outputs^[4]  |
| **Display** | 1920x1200@60Hz 24-bit RGB888 4-lane MIPI DSI |
| **Touch** | 64pin parallel 10-point capacitive touch connected to GSLX3680 controller | 
| **Camera** | IMX219^[5] 8MP connected using 4-lane MIPI-CSI interface |

[1]: V1.1A has a direct 4-lane 1920x1200 MIPI-display

[2]: V1.2A has a SSD2828 MIPI-RGB bridge converting 4-lane DSI to 1920x1200 24-bit RGB display

[3]: 5 GHz WiFi is by default Disabled on the stock Android image supplied by manufacturer

[4]: Unused by the vendor, but there are pads on-board for speakers. Which is fed by the Built-in class-D speaker-amplifier of the APX813

[5]: IMX219 is the same camera as used in the RPi camera V2


## Panel

![Photo of the Sanbot LCD Panel from backside](../../../blog/assets/sanbot_panel.JPG)

The panel is a `KD101N38-34NA-C2` from Kingdisplay. Kingdisplay is a well-known maker of small and mid-size LCD panels which are usually used in tablets such as
Acer, ASUS and RCA. 

When searching on the internet, I could not find information about this panel. But it is a 10.1 inch 1920x1200 resolution panel with a 4-lane MIPI-DSI interface.

## Mainboard

![Photo of the Sanbot Tablet Mainboard Rev1.1A from the front](../../../blog/assets/sanbot_a83t_tablet_front_v1.1.JPG)
![Photo of the Sanbot Tablet Mainboard Rev1.1A from the back](../../../blog/assets/sanbot_a83t_tablet_back_v1.1.JPG)

### The A83T SOC

The A83T is a SOC launched by the Chinese Semiconductor company Allwinner in September 2014. The SOC is based on the 28nm HPC process-node with a Octa-core Cortex-A7 and its PowerVR SGX544 it was primarily targeted at the mid-range tablet market. There are quite a few Tablets (also one SBC: Banana Pi M3) built with this SOC.

The information about this SOC was not available at first and it took quite some years for it to become publicly available. The manufacturer did also not provide much support for the chip in Linux-mainline, they instead offered an old Linux-3.4 codebase with binary blobs and were hesitant to cooperate with the open-source community.

The Sunxi team which is not affiliated with the manufacturer at all has collected information about this SOC over the years and documented it in its own [wiki-page on linux-sunxi.org](https://linux-sunxi.org/A83T). The documentation written by the Sunxi and the community is somewhat incomplete still but very useful, as it contains all the links to publicly available [Datasheets](https://github.com/allwinner-zh/documents/blob/master/A83T/A83T_User_Manual_v1.5.1_20150513.pdf) and [User Manuals](https://github.com/allwinner-zh/documents/blob/master/A83T/A83T_User_Manual_v1.5.1_20150513.pdf) as well as [released-SDKs](https://github.com/allwinner-zh/linux-3.4-sunxi/tree/A83T).


### Display connector

Figuring out the pinout of the Display connector took quite some effort.

But here is what I measured by using a Saleae Logic Analyzer & Multimeter:

| Pin | Signal | Pin | Signal |
|---| --- | --- | --- |
| 1  | +3.3V DC    | 18  | GND    |
| 2  | +3.3V DC    | 19  | DSI D0P   |
| 3  | NC    | 20  | DSI  D0N  |
| 4  | NC    | 21  | GND    |
| 5  | NC    | 22  |  DSI D1P  |
| 6  | NC    | 23  |  DSI D1N  |
| 7  |   NC  | 24  |  GND   |
| 8  |  NC   | 25  |  GND    |
| 9  |  GND   | 26  |  GND    |
| 10  | DSI D3P    | 27  | GND  |
| 11  | DSI D3N    | 28  | NC  |
| 12  |  GND   | 29  | NC |
| 13  | DSI D2P    | 30  | BL-psu: +30V DC |
| 14  | DSI D2N    | 31  | BL-psu: +30V DC |
| 15  |  GND   | 32  | BL-psu: +30V DC |
| 16  | DSI CLK    | 33  | BL-psu: +30V DC |
| 17  | DSI CLK    | 34  | BL-psu: +30V DC |


!!! warning annotate "Only applies to the 34 pin connector on Rev v1.1A"

    The pinout in the table above only applies to the 34 pin connector found on the v1.1A mainboard. The v1.2A has a 40 pin connector with
	possibly a different video interface than MIPI-DSI. 
	
	Please also note that this pinout might be incomplete/not completely correct. Only the D0, CLK pair and the power pins were measured. The lanes other than D0 and CLK might have different order but they are for sure DSI lanes.

### Camera connector

ToDo


### Touch connector

From looking at the board this connector pinout was extracted:

| Pin | Signal | Pin | Signal | Pin | Signal | Pin | Signal |
|---| --- | --- | --- | --- | --- | --- | --- | 
| 1   |  GND     | 17  | XI-17  | 33 | XI-1  | 49 | YI_7  | 
| 2   |  GND     | 18  | XI-16  | 34 | XI-0  | 50 | YI_8  | 
| 3   |  GND     | 19  | XI-15  | 35 | NC    | 51 | YI_9  | 
| 4   | XI_30    | 20  | XI-14  | 36 | NC    | 52 | YI_10 | 
| 5   | XI_29    | 21  | XI-13  | 37 | NC    | 53 | YI_11 | 
| 6   | XI_28    | 22  | XI-12  | 38 | NC    | 54 | YI_12 | 
| 7   | XI_27    | 23  | XI-11  | 39 | GND   | 55 | YI_13 | 
| 8   | XI_26    | 24  | XI-10  | 40 | GND   | 56 | YI_14 | 
| 9   | XI_25    | 25  | XI-9   | 41 | GND   | 57 | YI_15 | 
| 10  | XI_24    | 26  | XI-8   | 42 | YI_0  | 58 | YI_16 | 
| 11  | XI_23    | 27  | XI-7   | 43 | YI_1  | 59 | YI_17 | 
| 12  | XI_22    | 28  | XI-6   | 44 | YI_2  | 60 | YI_18 | 
| 13  | XI_21    | 29  | XI-5   | 45 | YI_3  | 61 | YI_19 | 
| 14  | XI_20    | 30  | XI-4   | 46 | YI_4  | 62 | GND | 
| 15  | XI_19    | 31  | XI-3   | 47 | YI_5  | 63 | GND | 
| 16  | XI_18    | 32  | XI-2   | 48 | YI_6  | 64 | GND | 

