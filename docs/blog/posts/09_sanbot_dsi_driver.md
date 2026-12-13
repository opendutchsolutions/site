---
date: 2026-12-13
authors: [Hoog-V]
categories: 
    - Reverse engineering
    - Robots
    - Sanbot
description: >
    Bringing up the display pipeline under mainline Linux, writing a DSI driver for the A83T DSI peripheral
title: On a Quest to find Sanbot's deepest secrets – Part 8 (Finally bringing up the DSI peripheral under mainline Linux)
comments: true
---

It has been a long time since I last wrote about the Sanbot on this blog. I made some progress in the meantime, but I procrastinated writing blog posts about it. It was a busy period with a lot of other projects and stuff that needed my attention.

But I am back with a small status update, well, many updates. This one specifically focuses on how I got the DSI peripheral working in the Allwinner A83T to get the internal display to work.

If you don't want to read the post, but just want the complete driver set (which compiles out-of-tree) for revision v1.1 boards, go to [this sanbot-elf-bsp GitHub page](https://github.com/opendutchsolutions/sanbot-elf-bsp). If you want to try the custom Linux image, which you can boot from a USB stick with the patched U-Boot loader, [download the latest unofficial Armbian release from GitHub](https://github.com/opendutchsolutions/sanbot-elf-armbian-image/releases).


## Some background info

I have to admit it took me quite some time to figure out which interface the display used, also because there are two revisions of the tablet mainboard with different FFC connectors (v1.1A and v1.2B): v1.1 has a 34-pin 0.5 mm pitch FFC and v1.2 has a 40-pin 0.5 mm pitch FFC. Each carries a different interface:

- v1.2 uses an SSD2828 bridge chip, which here converts MIPI-DSI to parallel RGB, so supposedly the 40-pin variant is an RGB-type interface display.

- v1.1, the revision I have, carries a MIPI-DSI signal over the 34-pin FFC, which I mapped out and which you can read about [on this page](https://opendutchsolutions.tech/projects/open_source/sanbot/sanbot_elf_tablet_hw/). The display takes the MIPI-DSI signal directly.

Now that we know there are two different mainboard revisions: this post only describes the progress I made on v1.1 boards, because that is the revision in the Sanbot I own. I know someone in my network who has a Sanbot with a v1.2 board. I will probably add support for the v1.2 revision as well in the near future.

## MIPI-DSI

Okay, MIPI-DSI is, I've got to admit it, hard to work with. The specification is only available to MIPI Alliance members, information is scarce, and at full speed this display link transfers about 3.6 Gbps of data (900 Mbps on each of the 4 lanes), which you can't capture with normal day-to-day equipment.

Luckily, the initialization commands for the display are still sent at a lower speed, which you can capture with a cheap logic analyzer. This part of the protocol is called MIPI low-power (LP) mode. There is some information about it online, as well as a decoder for the [Saleae logic analyzer I use](https://github.com/stawiski/Saleae-MIPI-DSI-LP-Analyzer).

With this logic analyzer I managed to capture the initialization sequence for the display, which only consisted of standard MIPI DCS commands:

- `SOFT_RESET`

- `EXIT_SLEEP_MODE`

- `SET_DISPLAY_ON`

No proprietary command sequence or calibration data was needed to initialize the display, which certainly helps with porting.

So eventually my panel driver for initializing the display under Linux became pretty simple, just the DCS commands and the reset/power toggle:

```c
static int qihan_lcd_power_on(struct qihan_lcd *ctx)
{
	int ret;

	ret = regulator_enable(ctx->power);
	if (ret)
		return ret;
	usleep_range(1000, 2000);

	if (ctx->vcc_mipi) {
		ret = regulator_enable(ctx->vcc_mipi);
		if (ret)
			return ret;
	}
	msleep(110);

	/* Reset pulse */
	if (ctx->reset) {
		gpiod_set_value_cansleep(ctx->reset, 1);
		usleep_range(10000, 12000);
		gpiod_set_value_cansleep(ctx->reset, 0);
		msleep(20);
	}

	return 0;
}

static int qihan_lcd_panel_init(struct qihan_lcd *ctx)
{
	struct mipi_dsi_device *dsi = ctx->dsi;
	int ret;

	ret = mipi_dsi_dcs_soft_reset(dsi);
	if (ret < 0)
		return ret;
	msleep(120);

	ret = mipi_dsi_dcs_exit_sleep_mode(dsi);
	if (ret < 0)
		return ret;
	msleep(150);

	ret = mipi_dsi_dcs_set_display_on(dsi);
	if (ret < 0)
		return ret;
	msleep(10);

	return 0;
}

static int qihan_lcd_prepare(struct drm_panel *panel)
{
	struct qihan_lcd *ctx = panel_to_qihan_lcd(panel);
	int ret;

	ret = qihan_lcd_power_on(ctx);
	if (ret)
		return ret;
	msleep(100);

	ret = qihan_lcd_panel_init(ctx);
	if (ret) {
		qihan_lcd_power_off(ctx);
		return ret;
	}
	msleep(200);

	return 0;
}
```

To get the right image settings, I reused the CLK, VBP, HBP, HSYNC and VSYNC parameters found in the old Android image (script dump), which resulted in this nice struct:

```c
static const struct drm_display_mode qihan_lcd_default_mode = {
	.clock		= 150000,

	.hdisplay	= 1920,
	.hsync_start	= 1920 + 44,
	.hsync_end	= 1920 + 44 + 16,
	.htotal		= 2044,

	.vdisplay	= 1200,
	.vsync_start	= 1200 + 8,
	.vsync_end	= 1200 + 8 + 8,
	.vtotal		= 1224,

	.width_mm	= 188,
	.height_mm	= 117,

	.type = DRM_MODE_TYPE_DRIVER | DRM_MODE_TYPE_PREFERRED,
};
```

With this information complete, let's look at the DSI peripheral in the A83T.

## A83T DSI peripheral

In mainline Linux the A83T is pretty well supported, except for, you guessed it... the DSI peripheral, which still has no mainline driver.

So by carefully piecing together the information from the [user manual](https://github.com/allwinner-zh/documents/raw/master/A83T/A83T_User_Manual_v1.5.1_20150513.pdf) and the [Allwinner BSP code for Linux kernel 3.4](https://github.com/allwinner-zh/linux-3.4-sunxi/blob/6964d467510849e3e262518cb87bff7ef92e01f5/drivers/video/sunxi/disp2/disp/de/lowlevel_sun8iw6/de_dsi.c), I managed to create a working driver.

The driver can be found [here](https://github.com/opendutchsolutions/sanbot-elf-bsp/blob/main/drivers/sun8i-drm/sun6i_mipi_dsi.c) and it reuses most of the sun6i driver, as the working principle is mostly the same.

The big difference between the sun6i (A31) and A83T DSI peripherals, however, is that the A83T has the D-PHY built in, while on sun6i the D-PHY is a separate block:

- Most of the logic could be reused, but many register offsets mean something different on the A83T, and the built-in D-PHY has its own registers in the DSI block. Its analog settings are not memory-mapped at all, but written indirectly through a code/data sequence in one of the PHY control registers.

- Clocks work differently, which hit me really hard late into the development of the driver. On the A83T the DSI module clock must not be locked to a fixed rate, like the sun6i driver does (297 MHz on the A31), because it shares the video PLL (pll-video0) with TCON0's pixel clock. Locking it starves TCON0.

- Sending DCS commands works differently. The A31's command registers don't exist on the A83T; instead, packets go through two packet registers (header and payload), and there is no completion flag, so the driver just waits a delay proportional to the payload length. Reading from the panel isn't supported yet.

