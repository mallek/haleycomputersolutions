---
title: "WiFi SWD Probe from a XIAO ESP32-C3"
date: 2026-09-28
description: "A XIAO ESP32-C3 flashed as a wireless debug probe, the dead nRF52840 dongle it brought back, and the bench version I built for it later."
tags: ["hw", "sw"]
chips: ["ESP32-C3", "SWD", "CMSIS-DAP", "OpenOCD"]
read: "5 min read"
thumb: assets/img/swd-probe-thumb.jpg
lead:
  src: assets/img/swd-probe-lead.jpg
  alt: "A small black perfboard with a XIAO ESP32-C3 at one end, four resistors and a blue light in the middle, and a pin header at the other end with three wires plugged in."
  caption: "The bench version, built in December 2026."
specs:
  - ["Probe board", "XIAO ESP32-C3"]
  - ["Protocol", "CMSIS-DAP 2.1 over WiFi"]
  - ["SWCLK", "D4"]
  - ["SWDIO", "D5"]
  - ["Reset", "D3"]
  - ["Series resistors", "220 ohm on clock, data and reset"]
  - ["Targets", "3.3 V only"]
  - ["Host", "OpenOCD (elaphureLink)"]
parts:
  - "Seeed XIAO ESP32-C3"
  - "3 x 7 cm perfboard, 24 x 10 holes"
  - "Two 7 pin socket strips"
  - "Four 220 ohm resistors"
  - "One LED"
  - "Pin headers and a jumper"
  - "Hookup wire"
files:
  - "<a href=\"https://github.com/windowsair/wireless-esp8266-dap\">wireless-esp8266-dap (probe firmware)</a>"
  - "<a href=\"https://github.com/windowsair/openocd-elaphurelink\">openocd-elaphurelink</a>"
  - "<a href=\"pinball-panel-repair.html\">The pinball panel it repaired</a>"
---

## The Goal

I had an nRF52840 USB dongle with no bootloader on it. Someone had overwritten it before the dongle got to me. Without a bootloader it does not show up over USB, so the only way back in is SWD, the two-wire debug port.

I did not own a debug probe. I did have a spare XIAO ESP32-C3.

## Hardware

The probe is the XIAO and three wires.

| Signal | XIAO pin | Notes |
| --- | --- | --- |
| SWCLK | D4 | Clock to target |
| SWDIO | D5 | Data to target |
| GND | GND | Shared ground |

<p class="callout">Do not connect the probe's 3V3 to a target that has its own USB power. Share ground only.</p>

I soldered a header on those three pins. Those were my first solder joints.

![Two photos side by side. On the left, the underside of a XIAO ESP32-C3 with wires soldered to its pin header. On the right, a blue USB dongle board with three wires soldered to pads near its edge.](assets/img/swd-probe-first.jpg "The first version. Left, the XIAO with its header. Right, the dongle with wires on its debug pads.")

## Firmware

The XIAO runs wireless-esp8266-dap, an open source project that turns an ESP board into a CMSIS-DAP probe that talks over WiFi. I backed up what was on the XIAO first, then flashed the prebuilt image.

The prebuilt image joins one fixed network name with one fixed password. I did not want to rebuild it, so I let the PC meet it halfway: a short script turns on the Windows hotspot with that name on 2.4 GHz. The probe joins and gets an address. `arp -a` shows which one.

## Driving it

The host side is a build of OpenOCD that speaks the probe's network protocol. No drivers and no USB passthrough.

```
openocd -f interface/elaphurelink.cfg \
  -c "cmsis-dap elaphurelink addr <probe address>" \
  -f target/nordic/nrf52.cfg
```

## What went wrong

Three things cost me time.

- **Mass erase needs a halt first.** `nrf5 mass_erase` fails unless you run `reset halt` before it.
- **`program` fails on a blank chip.** Over this link, `program file.hex verify` stops with "Error erasing sector". `flash write_image` followed by `verify_image` works.
- **Readback protection.** The chip can lock its debug port. `nrf52_recover` unlocks it by erasing everything, which was fine here.

## Result

The dongle has a bootloader again and shows up as a USB drive. Drop a firmware file on it and it flashes itself. The XIAO stayed wired to it for a while, because that pair was my nRF52 programmer.

## The bench version

In December I needed the probe for a board that was not the dongle, and loose wires soldered to a XIAO were not going to cut it. So the probe got a board of its own.

![Four views of a 3D model of a small perfboard: the wiring on the underside, two angled views, and the top with its output pins labeled GND, CLK, DIO, RST, TDO, TDI and 3V3.](assets/img/swd-probe-render.jpg "The model, drawn with Claude before I soldered anything. Top left is the wiring on the underside.")

What it adds:

- **Sockets.** The XIAO plugs into two socket strips.
- **A labeled output header.** GND, clock, data, reset, and the two extra JTAG lines, in a fixed order.
- **Series resistors.** 220 ohm on clock, data and reset, so a wiring mistake cannot push much current into either board.
- **A light.** In this firmware the pin it sits on goes high once the probe has joined WiFi and has an address. Dark means not ready.
- **A 3V3 jumper.** Off, the 3V3 output pin is dead. On, the probe powers the target. It stays off for anything that has its own power.

The model gave me a wire list with a name for every hole, and a map of the underside to solder from.

![The underside of the perfboard, with colored insulated wires running between solder joints, four bare wire links on the right, and strips of black tape holding the wires down.](assets/img/swd-probe-bottom.jpg "The underside as built. Bare links on the right, insulated wire for everything that crosses.")

Two things to know if you build one.

- **The letters on the bottom of the board run the other way.** Column A on top is column X underneath. The numbers match. It is easy to miss with the board flipped over.
- **Check with a meter before the XIAO goes in.** No beep between any two output pins. About 220 ohm from each socket to its output pin. 3V3 output open with the jumper off.

First power-up read 1.1 mV on the 3V3 output with the jumper off and 3.28 V with it on. Then I pointed it at the dongle again and read its full 1 MB of flash twice. Both copies matched.

## The second rescue

The board it was built for was the control panel from my pinball cabinet. The chip on it has no maker's mark and no tool knows how to program it.

The probe read that chip's memory, which is how I found the fault. Then it wrote 15,399 words back to it, one at a time, each one read back and checked. That was the fix. The whole story is in [the panel post](pinball-panel-repair.html).

![A green circuit board in the underside of an arcade control panel, with three jumper wires running to the probe board, which has a lit blue light.](assets/img/panel-lead.jpg "On the job. Three wires to the panel's debug header, jumper off, light on.")

## What I would change

- Build the firmware myself so the WiFi name is mine, and skip the hotspot trick.
- Try the JTAG lines. They are wired and I have not used them yet.
