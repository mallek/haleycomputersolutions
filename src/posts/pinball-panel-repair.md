---
title: "A Pinball Control Panel That Forgot Its Own Program"
date: 2027-01-02
description: "The add-on control panel for my Legends Pinball sat unpowered for eight months and came back sending junk. The cause was fading memory cells inside its chip. The fix was rewriting every word of its program through the debug port, with a probe I built for the job."
tags: ["hw", "sw"]
chips: ["Cortex-M0+", "SWD", "USB HID", "OpenOCD", "ESP32-C3"]
read: "15 min read"
thumb: assets/img/panel-thumb.jpg
lead:
  src: assets/img/panel-lead.jpg
  alt: "A green circuit board in the underside of an arcade control panel, with three jumper wires running from a header near its large chip to a small black board with a lit blue light."
  caption: "The probe, on the right, wired to the panel's debug header. The blue light means it has joined WiFi."
specs:
  - ["Panel", "AtGames arcade control panel, HAA290"]
  - ["Board", "HAA290-V1"]
  - ["USB ID", "0838:8918"]
  - ["Chip", "100 pin, marked 3802, ARM Cortex-M0+"]
  - ["Debug port", "SWD on a 4 pin header"]
  - ["Blank packets before", "95 percent"]
  - ["Blank packets after", "0 of 5,885"]
  - ["Words rewritten", "15,399"]
parts:
  - "<a href=\"wifi-swd-probe.html\">WiFi SWD probe</a>, bench version"
  - "Three jumper wires"
  - "Rigol DHO804 oscilloscope"
  - "Multimeter"
  - "Hair dryer and a hot air station"
  - "Canned air"
  - "Isopropyl alcohol"
files:
  - "<a href=\"wifi-swd-probe.html\">The probe that did the write</a>"
  - "<a href=\"first-scope-usb.html\">The scope work, in its own post</a>"
  - "<a href=\"https://archive.org/details/alp-control-panel-files\">The AtGames panel update, archived (the factory program)</a>"
  - "<a href=\"https://github.com/windowsair/openocd-elaphurelink\">openocd-elaphurelink</a>"
  - "<a href=\"../assets/files/panel-refresh-tools.zip\">panel-refresh-tools.zip (the scripts and a README)</a>"
---

## The Goal

My Legends Pinball cabinet has the add-on arcade control panel: a stick, six buttons and a trackball. It worked for more than six months. Then the cabinet sat switched off for eight months.

When I turned it back on, the menu scrolled by itself and the trackball pointer jumped around. On a PC the panel mostly failed to show up at all.

The easy way out was a new controller board wired to the same stick and buttons. I wanted to fix the board that was there. Board repair is the part I enjoy.

I did this one with Claude. I did the bench work. It did the code reading, wrote the scripts, and decoded the packets.

![A Windows game controller test window. The round point of view hat indicator at the lower right has its dot at the top.](assets/img/panel-phantom-up.jpg "The Windows controller test. The hat, lower right, reads up. That is the phantom Up.")

## What I ruled out

Most of the first day was spent proving what was not broken.

| Suspect | Test | Result |
| --- | --- | --- |
| USB cable | Swapped in a cable I know works | Same fault |
| The cabinet | Plugged a keyboard into it | Keyboard works |
| Power | Meter on the 5 V in and the 3.3 V rail | 5.06 V and 3.309 V |
| Stick, buttons, trackball | Unplugged all three | Bare board still fails |
| Solder joints on the chip | Pressed on the chip while it misbehaved | No change |
| Power-up | Reset the chip by its button, power steady | Still fails half the time |
| Supply noise | 22 uF capacitor across the 3.3 V rail | Not a fix |
| Dirt | Cleaned the board with alcohol | No lasting change |

![A green circuit board seen through a clear plastic cover, with a USB socket and two white wire plugs along its top edge.](assets/img/panel-cover.jpg "The board under its clear cover, in the underside of the panel.")

One real fault did turn up on the way. Stick left never registered. The switch measured fine on its own pins. The bad contact was in the plug on the harness, and alcohol and a few reseats cured it. That was a second fault, and it was not the one I was chasing.

![The underside of an arcade joystick with a clear plastic gate, four black switches, and a white five wire plug.](assets/img/panel-stick.jpg "The stick from below. All four switches tested good. The trouble was in the white plug.")

## It sends zeros

Windows kept naming the panel as device 0000:0000. A trace of what the panel actually sent explained it:

```
12 01 10 01 00 00 00 08 | 00 00 00 00 00 00 00 00 | 00 00
```

The first eight bytes are right. The rest, where the maker and product numbers belong, are zero.

USB data carries a checksum. Noise on the wire gets thrown away, so clean zeros can only come from the chip itself.

The same thing happened during play. The panel would send a report that was all zeros. An all-zero report means no buttons held, the stick pushed up, and both axes in one corner. That was my menu scrolling by itself.

## Heat and cold

The fault came and went, and it took a while to see what it followed.

- **Warm the whole board** with a hair dryer: ten clean button presses out of ten.
- **Let it cool** for ten minutes: one out of ten.
- **Reset it while cool**: still one out of ten.
- **Hot air on the big chip only**, through a hole in a piece of cardboard: clean within four seconds.
- **A short burst of canned air** on either side of the chip: blanks back within seconds.

So the fault was in the big chip, or right beside it.

![A close view of a large square chip with the markings 3802 and 2219 and a red paint dot. A pin header beside it is labeled 3V3, SDIO and SCLK.](assets/img/panel-chip.jpg "The chip. Its only markings are 3802 and 2219. The debug header is at the upper right.")

## Reading the chip

The chip has no maker's mark. I still do not know what it is.

The header next to it is labeled GND, SCLK, SDIO and 3V3, which looked like a debug port. I checked with the meter that nothing was holding those pins, then built a better version of [my WiFi debug probe](wifi-swd-probe.html) to ask.

The rule for the first attempt was read only. Unlocking a protected chip normally wipes it.

The port answered. It is an ARM Cortex-M0+ and it was not locked. I read the whole memory forty times and compared the copies.

Two things came out of that.

- **The program matches the factory file.** AtGames published an update for this panel, for "controls and buttons that stop working". Someone archived it. My chip held the same program except for two bytes, and those two bytes are the version number.
- **A few bits would not hold still.** The same address read differently from one read to the next. It was always a 0 that sometimes read as a 1. That is what flash memory does when its cells are losing their charge.

Then I got it wrong for three days. I heated the chip while reading it, and the weak bits got worse when warm. The blanks got better when warm. Those point opposite ways, so I decided weak memory did not explain the blanks.

## The scope

The next suspects were the power rail, the reset line, the clock and the USB signal. Those need an oscilloscope, and mine arrived on New Year's Eve. That work is [its own post](first-scope-usb.html).

The short version: everything outside the chip measured healthy. And the blanks turned out to have a shape. Answers go out in packets of eight bytes, and a blank always takes out a whole packet. Here is one answer, with what the chip should have sent above what it did send:

```
should be  09 02 3B 00 02 01 00 A0 | 32 09 04 00 00 01 03 01 | 02 00 09 21 10 01 21 01
was sent   00 00 00 00 00 00 00 00 | 32 09 04 00 00 01 03 01 | 00 00 00 00 00 00 00 00
```

About one packet in two came out blank, a different one each time, each with a valid checksum.

## The official update could not run

AtGames's update and my chip differ by a version number and nothing else. So the official cure changes no code. If it works, it works by writing the same program over itself.

That made a rewrite worth trying. Before I did, Claude took the chip's loader apart from my backup, so I knew what an update would do to the board. There is no erase step. Each word is written in place, so an update that stops halfway leaves a complete program behind.

The cabinet runs the update from a USB stick. I tried it twice.

- **At room temperature.** The cabinet said it could not detect the panel, then found it, then stopped at "go to update mode please waiting..." and reported that it failed.
- **With the chip warmed.** It failed again, and this time it left the panel dead.

My reading is that the fault blocked its own cure. The cabinet asks the panel to switch into update mode and waits for the answer. The panel was blanking half its answers.

The second try did damage. The loader keeps a marker that says the program is good to run. The failed update left that marker erased, so the chip sat in its loader and sent no stick or button data at all.

<p class="callout">The cabinet deletes the update trigger file from the USB stick every time it shows the dialog. If the dialog stops appearing, that is why.</p>

## Writing through the probe

The usual tools cannot write to a chip they do not recognize. But the loader's own code showed how this chip writes its memory: set one register to unlock, store the word, and the hardware does the rest.

That is simple enough to do by hand through the debug port. Stop the processor, unlock, store one word, read it back, lock, let it run.

I took it one step at a time and measured after each.

- **One word.** A word in empty filler that read wrong 155 times out of 200. After the rewrite it read right 400 times out of 400. So a rewrite does cure a weak cell, and the method works.
- **The marker.** Four words. The panel went back to running its program.
- **A comparison.** Minutes apart, same chip, no heat: zero blanks out of 1,245 packets while in the loader, and 61 percent blank while in the program. The loader and the program each carry their own copy of the USB code. So the chip's USB hardware was fine, and the fault was on the program's side.
- **The five known weak words.** Each rewritten with the value it was supposed to have.

| | Blank packets |
| --- | --- |
| Before the five words | 1,394 of 1,465 (95 percent) |
| Right after | 0 of 2,925 |
| After a restart | 0 of 5,855 |

Five words. One of the weak bits sat in a jump instruction in the program's main loop. Read wrong, it sent the program into the middle of a different routine. That fits everything: the fault came and went with how that one cell read at the time.

So weak memory did explain the blanks. My heat test had been watching the wrong bits.

Then the follow-through, because other cells were surely on their way out.

- **The whole program**, from the factory file: 11,303 words in 216 seconds, every one read back and checked.
- **The loader and start-up code**, from my backup: 4,096 words in 73 seconds.

After that, ten full reads of the chip showed no bit changing anywhere. That was a first for this board. The last measurement was 0 blank packets out of 5,885.

## What went wrong

- **My blank meter measured nothing for a while.** It asked the panel for data that Windows answers from its own stored copy. The answers were perfect because the board was never asked.
- **Heat from one inch.** The plan was hot air from a foot away. I held it at an inch. At an inch the blanks stopped and a bit in the loader started misreading instead.
- **A test pad came off the board.** I had soldered a header to the USB test pads for the scope. It snapped off during the day and took one pad with it. It was only a test point, so I left it.
- **Right and up stopped working** after I put everything back together. A wire terminal had backed out of the stick's plug. The plug is glued at the factory and I had pulled on the wires to get it off. Pushing the terminals back in from behind fixed it.

![A close view of a white five wire plug on the edge of a circuit board, with red, orange, yellow, green and black wires. The board is labeled P1 JOYSTICK.](assets/img/panel-stick-plug.jpg "The stick's plug on the board. One of these terminals had backed out.")

<p class="callout">A failed update is not always harmless. Mine left the panel parked in its loader, and the only way back was the debug port.</p>

## Result

The panel is back in the cabinet. Every direction and every button works, and it plays better than it ever has.

![The control panel back in the Legends Pinball cabinet with a table running](assets/img/panel-cabinet.jpg "Back in the cabinet, with Monster Bash running.")

## What I do not know yet

- **How long it will hold.** These cells faded once. They are freshly written now, and I do not know whether that buys eight months or eight years. If the fault comes back, the same refresh takes five minutes.
- **What the chip is.** Everything here was worked out from the chip's own code.
- **Whether the cabinet's update works on a healthier panel.** It could not on mine. On a panel that is only starting to fail, it might.

## If yours does this

The signs were a menu that moves by itself, a trackball pointer that jumps, and a PC that lists the panel as an unknown device or with an ID of all zeros. It was worse cold and better warm.

What cured it was rewriting the chip's program with the same program. The official update does exactly that, so it is the first thing to try. Know the risk before you do: mine failed twice, and the second failure left the panel dead until I could reach the debug port.

If the update cannot get started, the debug header is the other way in. Everything I used is below.

<p class="callout">This has been done on exactly one board. It writes to a chip nobody has identified. If it goes wrong you may end up with a dead panel, and that risk is yours.</p>

### What it fits

- **Board:** HAA290-V1, printed on the board.
- **Chip:** 100 pins, marked 3802, with a header beside it labeled GND, SCLK, SDIO, 3V3.
- **USB ID:** 0838:8918.
- **Program:** the one in AtGames's update file, `atg_control_panel_usb.bin`, 45,276 bytes.

If any of those differ on yours, the addresses here are probably wrong for you. Read with them if you like. Do not write.

### What you need

- **A debug probe** that speaks CMSIS-DAP at 3.3 V. Mine is [the XIAO probe](wifi-swd-probe.html). An ordinary USB one should do the same job. I have not tried one.
- **OpenOCD and Python 3.**
- **The update file**, from the archive link in the Files list.
- **Three wires:** ground, clock to SCLK, data to SDIO. Leave 3V3 alone. The panel runs from its own USB cable.

### The chip's memory

| Where | What is there |
| --- | --- |
| 0x0000 to 0x3FFF | Start-up code, shared routines, and the loader |
| 0x4000 to 0xF09B | The program. The update file, minus its first 0x40 bytes |
| 0x100A0, four words | The start-up marker |

The marker decides what the chip does at power-up. With 0x13131919 in all four words it runs the program. With anything else it stays in the loader and sends no stick or button data.

### How a write works

```
halt     write 0xA05F0003 to 0xE000EDF0
unlock   write 5 to 0x04000040        (0x0A for the marker words)
store    write the 32 bit word to its address
check    read it back
lock     write 0 to 0x04000040
run      write 0xA05F0000 to 0xE000EDF0
restart  write 0x05FA0004 to 0xE000ED0C
```

The chip erases and programs that one word by itself. There is nothing else to it.

A store that changes the value can come back from the probe as "Failed to write memory". Read the word back. The read decides, not the error.

### The order to do it in

- **Read first, many times.** Twenty copies of the whole memory. Nothing is written.
- **Vote.** Take the value most reads agree on for every byte. The bytes that changed between reads are your weak cells. If there are none, your fault is something else and this will not help.
- **Keep those reads.** They are the only backup of your chip.
- **Fix the marker** if it is not 0x13131919 four times.
- **Prove it on one word.** Pick a weak one, count how it reads, rewrite it, count again.
- **Refresh the program** from the update file. 11,303 words, about four minutes.
- **Refresh the low area** from your own best copy. 4,096 words, a bit over a minute. There is no factory file for this part, so be sure of your copy first. On my board the program alone cured the fault.
- **Read again, then restart.**

Do all of it at room temperature. Heat made my fault better and some weak cells worse.

### The scripts

[panel-refresh-tools.zip](../assets/files/panel-refresh-tools.zip) has the scripts from that night, tidied so the paths are not mine, and a README with the exact commands for each step.

- `read-chip.tcl` copies the memory out, as many times as you ask.
- `best-copy.py` does the vote and tells you how healthy the chip looks.
- `make-refresh.py` builds the write script for one word, the program, or the low area. Every word is read back, and it stops at the first one that will not take.
- `marker-read.tcl`, `marker-write.tcl` and `restart.tcl` do what they say.
- `usbask.py` counts blank packets from a Windows PC, so you can measure before and after.

If you try this on your own panel, I would like to hear how it went.
