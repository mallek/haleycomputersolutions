---
title: "A Six-Sided Bit Tower Made of Printed Skadis Panels"
date: 2026-12-26
description: "Six printed pegboard panels in a hexagon, with a carry caddy that lifts out of the middle. The design went quickly. Getting the printer to lay PETG without knocking parts loose took most of the week."
tags: ["3d", "lab"]
chips: ["Skadis", "PETG", "PLA", "Fusion 360", "Prusa MK4S"]
read: "8 min read"
thumb: assets/img/tower-thumb.jpg
lead:
  src: assets/img/tower-lead.jpg
  alt: "Two photos of a six sided tower made of black pegboard panels with orange caps and an orange handle. On the left, a face with four rows of driver bits. On the right, an open face with bottles and a case standing on a tray inside."
  caption: "Left, the face with the bit rack. Right, one face open, with the caddy tray inside."
specs:
  - ["Across the flats", "197 mm"]
  - ["Corner to corner", "227 mm"]
  - ["Height", "238 mm, 314 with the handle"]
  - ["Faces", "6, each 110 x 230 mm"]
  - ["Slots per face", "23"]
  - ["Materials", "Black PLA, orange PETG"]
  - ["Filament", "about 480 g PLA, 440 g PETG"]
  - ["Printer", "Prusa MK4S, 0.4 mm nozzle"]
parts:
  - "6 printed panels"
  - "Printed base and top ring"
  - "Caddy: printed lid and tray on a 3/4 in dowel"
  - "Three piece printed handle"
  - "5 M3 heat-set inserts"
  - "M3 screws, nuts and Skadis T-nuts"
  - "6 mm disc magnets and small bar magnets"
  - "10 in bamboo lazy susan (on its way)"
  - "Links to the bought parts are in What I bought, below"
files:
  - "<a href=\"https://www.printables.com/model/1051202-ultimate-bit-holder\">Ultimate Bit Holder by Carlos Gonzalez (the tower this started from)</a>"
  - "<a href=\"https://www.printables.com/model/450444-skadis-t-nut-mounting-system-threaded-for-m3-or-un\">Skadis T-nut mounting system by ORM (the T-nuts the holders hang on)</a>"
  - "<a href=\"https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/4254\">Prusa firmware issue 4254 (first layer too low)</a>"
  - "Printable files <span class=\"todo\">[GOING UP ON PRINTABLES]</span>"
---

## The Goal

My driver bits lived in a stack of cases, and digging through that stack was one of the biggest pains on my bench.

Then I saw Carlos Gonzalez's [Ultimate Bit Holder](https://www.printables.com/model/1051202-ultimate-bit-holder): a six sided plywood tower on a lazy susan, covered in printed bit holders. I wanted one, with two changes. The faces would be Skadis panels like the boards on my wall, so anything that hangs on the wall can hang on the tower. And it would be printed, in the black and orange the rest of the bench already wears.

## The design

- **Six panels.** Each is 110 x 230 x 5 mm with the Skadis slot pattern. The long edges are cut at 30 degrees, so six of them close into a hexagon.
- **A base and a top ring.** Both have a groove 6 mm deep that the panels stand in. An M3 screw goes through the wall of the cap into the end of every other panel and cuts its own thread there.
- **A dowel up the middle.** 3/4 inch, from the hardware store.
- **Holders on T-nuts.** The same M3 T-nut mount I use on the wall, printed from [ORM's Skadis T-nut model](https://www.printables.com/model/450444-skadis-t-nut-mounting-system-threaded-for-m3-or-un). A 40 bit rack, a comb for long bits and files, and a rail of magnets that holds them against the comb. The pocket sizes came from measuring Carlos's holders. The parts are redrawn to fill a face.

The model is one Fusion 360 script, written with Claude. Every measurement is a named number at the top, so a fix is a number change and a rerun.

### The caddy

The first plan had a solid top with a handle on it. Partway in, I changed my mind. The tower lives on the bench. What I want to carry is a handful of bits and drivers to a job in the kitchen.

So the top became a ring, and the middle became a caddy: a lid with tool holes and bit pockets, the dowel, and a tray at the bottom with a rim. It lifts straight out by the handle. Three turn tabs on the ring swing over the edge of the lid when I want the handle to lift the whole tower.

![The caddy standing on the bench beside the tower: an orange handle on a black lid full of bits, a wooden dowel, and an orange tray at the bottom holding bottles of oil and threadlocker](assets/img/tower-caddy.jpg "The caddy out of the tower: lid, dowel and tray, all on one handle. The shorter first handle is on the bench to the right.")

## Small prints first

![On the left, a white hexagonal base on the printer bed. On the right, the same base on the bench with a dowel standing in it and two black pegboard panels in its grooves.](assets/img/tower-mockup.jpg "The first base, in white PLA I had spare. Two panels and the dowel stand in it without help.")

Every fit in this build got its own small test before the big part.

- **Panel slots.** The first panel had slots at the size of the real board, 5.0 x 15.0 mm. They printed 5.0 x 14.6. The T-nut went in very tight and would not come back out. At 5.3 x 15.6 with a small chamfer, T-nuts drop in and pull out.
- **The groove.** One corner cut out of the base prints in 18 minutes. Two of them hold two panels upright, which was enough to trust the groove width.
- **Heat-set inserts.** A block with three hole sizes. Holes in PETG came out about 0.3 mm smaller than drawn on my printer, and 0.2 mm smaller in PLA.
- **The whole base.** The first one was white PLA I had spare. It turned into the mock-up once the caps went orange.

## What went wrong

### Walls that were hollow inside

![A close view of an orange printed ring on the print bed, with a rough scar running along its outer wall](assets/img/tower-wall.jpg "The top ring on the bed. The scar on the outer wall, left of the screw hole, is what the peeling fill left behind.")

The walls of the caps are 3 mm thick. With three perimeters, the slicer lays three lines from each side and leaves a strip half a millimeter wide down the middle. It filled that strip with thin wisps of infill. The wisps peeled up and scraped the nozzle.

Four perimeters make the wall solid from top to bottom. Any 3 mm wall on this printer gets four now.

### Blobs and layer shifts

![An orange hexagonal print on the bed with its upper layers pushed sideways and loose strings hanging off one edge](assets/img/tower-shift.jpg "The tray after a shift. The infill layers sit to the right of the solid layers under them.")

The tray failed twice, the same way both times. The nozzle scraped the print, collected plastic, and dropped it as a blob every few layers. On a later pass it hit a hardened blob and the head was knocked off course.

What I tried, in order:

- **Tightened the nozzle.** It was loose in the heater block, which is a real fault. The next test still loaded the nozzle up.
- **Slower, with less flow.** That got me one good tray. It hid the problem and did not fix it.
- **Dried the filament** for six hours. That did not fix it either.

Then I found [an open issue on the printer's firmware](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/4254) with a long line of people describing the same thing. The explanation there: the printer probes the bed with the nozzle near 170 C and then prints much hotter. The nozzle grows, and the first layer goes down lower than asked. Prusa's firmware team says on the thread that it is still open, and that the workarounds for now are a small Z offset in the slicer or probing closer to print temperature.

So I printed a ladder: five patches, one layer each, with the Z offset stepped up by hand from patch to patch.

![Five orange rectangles, each one layer thick, in a row on the print bed](assets/img/tower-ladder.jpg "The ladder. Five patches in one print, one layer each.")

| Offset | First layer |
| --- | --- |
| 0 | Ribs between every pass, and the nozzle tearing up crumbs of plastic |
| +0.02 mm | Better, still ribbed |
| +0.04 mm | Flat, lines fused |
| +0.06 mm | Best looking from the top, but the outline started to move when the next pass came by |

Every patch was bonded line to line when I flexed it, so the window on my printer is +0.04 to +0.06 mm. I went with +0.04, and PLA wanted the same. The full base, a plate-sized part, printed clean at that height.

I also tried the other workaround, probing at print temperature. That did not work for me with PETG. The nozzle oozes while it probes and left little blips on the sheet at the probe points, and the patches came out too high, with lines that did not bond. I wrote both results up on the issue.

<p class="callout">One change per test. Slowing down and cutting flow got me a good part, and hid the real cause for a day.</p>

### Fast walls

![An orange rack with four rows of hexagonal pockets. The upper half of every row is shifted sideways, and a dark lump sits on the front row.](assets/img/tower-rack.jpg "The first bit rack. Everything above the shift is half a pocket to the left. The dark lump on the front row is cooked plastic that fell off the nozzle.")

With the first layer fixed, the bit rack still shifted at 80 percent. I ran it again and stood next to it, and had to stop and clean the nozzle three or four times to get a finished part.

This time I compared my print file with Prusa's stock PETG profile, one setting at a time. My "slow" walls were still two to three times faster than stock, and the speed knob on the printer does not touch acceleration at all. The rack is almost nothing but walls: forty small pocket loops on every layer.

The next two prints went out at stock speeds. The first came out much better. The second left nothing on the nozzle and needed no help from me. Two short prints is support, not proof. The next rack will settle it.

### Tabs that turn their own screw

Each turn tab is a flat piece under a screw head. Turn the tab and the screw turns with it, so it works loose. The fix on order is an M3 shoulder screw with a wave washer. The shoulder bottoms out on the brass insert, so the screw is locked and the tab turns freely around it.

### A handle I could not get my hand under

![The top of the tower with a low orange handle. The handles of the drivers standing in the lid reach higher than the grip.](assets/img/tower-handle.jpg "The first three piece handle. The tools stand taller than the grip.")

The first handle design was one piece, printed lying down. A round grip lying on the bed only touches it along a thin line, so it needs a brim, and the brim ends up on the part you hold. So the handle became three pieces: two mounts printed on their sides, and a round grip printed standing up, joined by an M3 screw into a heat-set insert at each end.

It looked right and I could not use it. My knuckles hit the bits standing in the lid. The mounts are an inch taller now.

![A side view of the lid with a tall orange handle. The grip sits well above the bits and drivers standing in the lid.](assets/img/tower-handle-tall.jpg "The taller handle. There is room for a hand between the grip and the bits now.")

One more thing about that grip. The two screws sit on the grip's own axis, so twisting the grip in your hand slowly backs one of them out. A drop of threadlocker on the tip of each screw is the fix for now. A key between the grip and the mounts would be the real one.

## In use

![The top of the tower from above: a black lid inside an orange ring, with bits, sockets and drivers standing in it around a tall orange handle](assets/img/tower-lid.jpg "The lid. Tool holes with sleeves underneath, bit pockets with a magnet in the bottom of each, and two of the turn tabs on the ring.")

- The rack holds 40 bits at 45 degrees, with a small magnet glued into the bottom of each pocket. Three of the 40 pockets are too tight for a bit. I do not know yet if that is the rough print or the glue.
- The magnet rail holds needle files and a knife against the comb below it.
- Things from the wall fit as they are. The battery holder and the spool hook in the photos are other Skadis prints, not part of this build.
- One face is open in the photos, so the tray is in reach without lifting the caddy out.

## What I bought

The printed parts are most of the build. This is the rest, with links to the same items on Amazon. These are affiliate links. As an Amazon Associate I earn from qualifying purchases.

- **Filament.** <a href="https://link.amazon/B00IyoXdK" rel="sponsored noopener">Prusament PETG in Prusa Orange</a> for the caps, tray, handle and holders. <a href="https://link.amazon/B0delgJ9Q" rel="sponsored noopener">ELEGOO Rapid PLA Plus</a> in black for the panels and the caddy lid.
- **Heat-set inserts.** <a href="https://link.amazon/B03EWttG8" rel="sponsored noopener">ruthex M3 x 5.7</a>. The tower takes five.
- **M3 screws.** An <a href="https://link.amazon/B05msuBsB" rel="sponsored noopener">M3 socket head assortment kit</a>. The tower uses the 8, 10 and 12 mm lengths.
- **Wood screws.** <a href="https://link.amazon/B0bB9FUox" rel="sponsored noopener">#6 x 1/2 inch pan head, black oxide</a>, for the screws into the dowel. It needs the pan head there.
- **Lazy susan.** A <a href="https://link.amazon/B0bm2TQvX" rel="sponsored noopener">10 inch black bamboo one</a>. It has not arrived yet, so it is not in the photos.
- **Magnets.** <a href="https://link.amazon/B0d030ORh" rel="sponsored noopener">Discs sold as 6 x 2 mm</a> for the rack and the lid, and <a href="https://link.amazon/B0906GLIm" rel="sponsored noopener">bars sold as 10 x 5 x 2 mm</a> for the magnet rail. Mine measure 6 x 1.7 mm and 9.5 x 4.5 x 1.7 mm, and the pockets are drawn for those numbers. Measure yours before you print a holder.
- **Glue activator.** <a href="https://link.amazon/B03ZCXCD0" rel="sponsored noopener">Stick Fast aerosol activator</a>, to set the CA glue under the magnets.
- **For the new tabs, not tested yet.** <a href="https://link.amazon/B0cQsiYw3" rel="sponsored noopener">M3 shoulder bolts</a> with a 4 mm shoulder, 6 mm long, plus a <a href="https://link.amazon/B0aGFobNj" rel="sponsored noopener">wave washer kit</a> and a <a href="https://link.amazon/B00UmBW0U" rel="sponsored noopener">flat washer kit</a>.

The dowel is from the hardware store.

## Still to do

- Put it on the lazy susan. The base has four screw holes waiting for it.
- Test the shoulder screw tabs.
- Print the rack again at stock speeds.
- Holders for the other faces.
- Put the files on Printables, as a remix of Carlos's model.
