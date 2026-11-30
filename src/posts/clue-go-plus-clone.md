---
title: "Pokemon GO Plus+ Clone on an Adafruit CLUE"
date: 2026-11-20
description: "A backup of my own Pokemon GO Plus+ running on an Adafruit CLUE, with catch animations on the screen and a printed Poke Ball case that took three tries."
tags: ["hw", "sw", "3d"]
chips: ["nRF52840", "BLE", "Adafruit CLUE", "OpenSCAD"]
read: "6 min read"
thumb: assets/img/clue-thumb.jpg
lead:
  src: assets/img/clue-lead.jpg
  alt: "A red, black and white 3D printed case shaped like a flat Poke Ball, with a small screen showing a sleeping blue creature"
  caption: "The finished case. The lines across the screen are a crack, and the crack is why the case exists. The screen has since been replaced."
specs:
  - ["Board", "Adafruit CLUE"]
  - ["MCU", "nRF52840"]
  - ["Screen", "1.3 in color TFT, 240x240"]
  - ["Power", "3 x AAA"]
  - ["Identities", "3, switchable"]
  - ["Case", "about 69 x 96 x 20 mm"]
  - ["Material", "PLA"]
  - ["Runtime", "9 days on the first set of cells"]
parts:
  - "Adafruit CLUE"
  - "3 x AAA holder with switch (Adafruit 727)"
  - "Printed case: red tray, white tray, black chassis"
  - "Printed emblem: black ring, white dot"
  - "Apple AirTag"
files:
  - "<a href=\"https://www.printables.com/model/1925937-poke-ball-pocket-case-for-adafruit-clue-3xaaa-pack\">Case files on Printables</a>"
  - "<a href=\"https://github.com/kiyoukan/nRF52-go-plus-plus-backup-\">nRF52-go-plus-plus-backup (firmware this is forked from)</a>"
  - "<a href=\"https://www.thingiverse.com/thing:4347306\">Adafruit CLUE Case by wesmat (starting measurements)</a>"
  - "<a href=\"https://learn.adafruit.com/adafruit-clue\">Adafruit CLUE docs</a>"
---

## The Goal

I own a Pokemon GO Plus+. I wanted a backup of it that I could carry instead of the real one, and I wanted the backup to tell me more than one button and a buzz can.

The first version was a bare board with a light ring, written up as the [pocket BLE gadget](pocket-ble-gadget.html). This is the second version. It runs on an Adafruit CLUE, which has the same radio chip plus a color screen and two buttons.

## Where the identity comes from

Every Plus+ carries its own identity, and the game checks it when the device pairs. A clone needs that identity, and it is not sent over the air in a form you can copy. It sits in a flash chip on the board. Reading that chip is covered in the [teardown](ble-accessory-teardown.html).

Two things I learned the slow way:

- **The identity is tied to the device's Bluetooth address.** The real identity with a made-up address stalls partway through pairing. With the real address it completes.
- **So the clone and the original are the same device to a phone.** They cannot both be switched on near it. One at a time.

The identity files are the one part of this project that never leaves my machine. They are not in any repository and they will not be in the downloads here.

## Hardware

The CLUE does almost everything on its own.

| Part | Job |
| --- | --- |
| nRF52840 | Bluetooth, and runs the firmware |
| 1.3 inch screen | Status, counters, animations |
| Button A | Hold 5 seconds: factory reset |
| Button B | Wake the screen |
| A and B together | Hold 1.5 seconds: settings menu |
| Battery plug | 3 x AAA pack with its own switch |

The CLUE has no battery charger on it, so a rechargeable cell would need a second board. Three AAA cells in a holder with a switch was the simple answer.

## Firmware

The firmware is a fork of an open source Plus+ backup project for nRF52 boards. My changes are the CLUE port and everything on the screen.

- **More than one identity.** The board holds a table of identities, one for each Plus+ in the house. The settings menu picks one. Switching wipes the saved pairing and restarts, the same as a factory reset on a real unit.
- **It presses its own button.** When the game says something is in range, the firmware answers the way a button press would. There is no hardware modification.
- **Counters.** Caught and fled, on the screen. They live in memory only, so they go back to zero when it restarts.
- **Animations.** A catch closes a ball and throws stars. A spin flips a disk. A small yellow friend pops up when the game finishes connecting. Each one runs for about two seconds, then the screen goes dark again to save the cells.
- **One easter egg.** Five quick presses of B. That is what is on the screen in the photo at the top.

The animations are drawn by code, with no stored pictures. To work on them without flashing the board every time, I built the same drawing code on the PC and had it write the frames out as a GIF.

Loading the firmware is drag and drop. Double-tap the reset button, the CLUE shows up as a USB drive, and you copy one file onto it. I have done it from a phone with a USB adapter.

## The case

The first CLUE rode in a pocket with nothing around it, and the screen cracked. The case had a short list of jobs:

- Keep pocket pressure off the glass.
- Hold the board and the battery pack as one piece.
- Buttons I can press but a pocket cannot. Holding A for five seconds is a factory reset.
- Reach the power switch, the USB port, and the reset button without opening it.
- Look like a Poke Ball, using filament I already had.

![A 3D render of the case: red top, white bottom, black band with a round emblem](assets/img/clue-render.jpg "The model. Board under the red half, battery pack under the white half.")

The board and the pack sit end to end, like a deck of cards, not stacked. Stacked would have been about 34 mm thick. Side by side it is 20 mm.

### Parts

![An exploded 3D render showing the red tray, white tray, black chassis, and the two emblem pieces](assets/img/clue-exploded.jpg "Five printed parts. No screws.")

- **Red tray.** Front and sides around the board. The glass sits about 4 mm below the face, and the buttons sit at the bottom of finger wells.
- **White tray.** Front and sides around the battery pack, with a window for the switch.
- **Black chassis.** The back plate for both halves and the band between them.
- **Ring and dot.** Decoration, glued to the band.

Each tray slides onto the chassis toward the band, like the lid of a pencil box. Springy tongues on the trays snap into pockets in the band and hold everything shut.

![The CLUE board lying beside the black chassis, joined by the battery wire](assets/img/clue-chassis.jpg "Board out. The battery wire runs from the pack, through the band, and behind the board.")

![The red tray partly slid onto the black chassis, with two snap tongues pointing at the band](assets/img/clue-slide.jpg "Red tray going on. The two tongues are the latch. The pack tray in this photo is a test print in black.")

### How it was designed

The case is one OpenSCAD file. Every measurement is a named number at the top, so a fix is a number change and a new export. Positions of the screen, buttons and ports come from Adafruit's board file. The pocket sizes for the board and the pack started from an existing CLUE case by wesmat, measured off the model. The design itself is new.

## What went wrong

![The CLUE board sitting in a thin yellow test print](assets/img/clue-fit.jpg "Fit test. A slice a few millimeters tall prints in minutes and answers the same questions as the full part.")

- **The battery plug.** It goes into the top edge of the board, not the side. The first fit test had a wall exactly there. The case grew 5.5 mm to make a gutter for the plug and wires.
- **The switch.** Too deep in its window to reach. Thinner wall, bigger window, chamfered edge.
- **The pack tray would not stay on.** The first two full prints held it with small bumps, which is friction, and friction lost. The fix was the snap tongue: an arm 6 mm wide with a 0.8 mm barb that drops into a pocket. I printed just that corner as a test piece before printing the whole case again.
- **A strap I did not need.** I added a loop around the band to lock the tongues down. It was always a little loose, and it made the back uneven. The tongues hold on their own, so the strap is gone.
- **Changing batteries without opening the case.** The first design had a window so the pack's own door could slide out. It made that half too weak. Now the white tray comes off to change cells.

![An early yellow print held in one hand, with the battery pack showing through a gap in the side](assets/img/clue-door.jpg "An early full print in yellow, with the gap for the battery door. This is the version that would not stay together.")

<p class="callout">Print the small piece first. Every problem on this list showed up in a part that took minutes, not hours.</p>

## How it carries

- **Battery.** The first set of AAA cells lasted 9 days. That was shorter than I wanted, so the firmware got a settings menu with two battery savers: how long the screen stays lit after a press (10 seconds to 2 minutes), and a switch that turns the animations off. It also shuts itself down after 15 minutes with no phone.
- **Size.** It is a little bulky, thicker than a phone. I like it that way. It is easy to find in a pocket and easy to hold.
- **Not losing it.** There is an Apple AirTag inside, so the case shows up in Find My.

The case is printed in PLA. The files are [on Printables](https://www.printables.com/model/1925937-poke-ball-pocket-case-for-adafruit-clue-3xaaa-pack).

## What I would change

- A proper pocket for the AirTag. Right now it is tucked in, and the case was not designed around it.
- A clip for the battery wire. Closing the red tray pushes the slack toward the band, where it can get pinched under a tongue. The clip is modeled and not printed yet.
- Save the counters so they survive a restart.
- Run another set of cells until it dies, to see what the battery changes bought.
