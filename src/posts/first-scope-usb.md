---
title: "First Oscilloscope: Earthing It, Then Reading USB Off One Wire"
date: 2027-01-01
description: "My first scope arrived on New Year's Eve. The first evening went to earthing it properly. Then it went onto a broken control panel's USB line, and we read the packets out of the raw trace one bit at a time."
tags: ["hw", "lab"]
chips: ["Rigol DHO804", "USB full speed", "SCPI", "Python"]
read: "9 min read"
thumb: assets/img/scope-thumb.jpg
lead:
  src: assets/img/scope-lead.jpg
  alt: "A Rigol DHO804 oscilloscope on a desk with a yellow trace on its screen that drops low, rises, and drops again."
  caption: "The scope at the desk. On screen is one tap of the panel's reset button, which turned out to be two."
specs:
  - ["Scope", "Rigol DHO804, 4 channel, 70 MHz, 12 bit"]
  - ["Sample spacing used", "3.2 ns"]
  - ["USB speed", "Full speed, 12 million bits a second"]
  - ["Bit time, standard", "83.33 ns"]
  - ["Bit time, measured", "83.34 ns"]
  - ["Longest record", "25 million points, 400 ms"]
  - ["Panel clock, measured", "32.768 kHz"]
parts:
  - "Rigol DHO804"
  - "The four probes it came with"
  - "Green and yellow earth lead"
  - "Multimeter"
  - "4 pin header soldered to the board's USB test pads"
files:
  - "<a href=\"../assets/pages/usb-packet.html\">Reading a USB packet off the scope (interactive page)</a>"
  - "<a href=\"pinball-panel-repair.html\">The control panel this was all for</a>"
---

## The Goal

I bought my first oscilloscope to find out what was wrong with [a pinball control panel](pinball-panel-repair.html). By the time it arrived I had run out of things a multimeter could tell me. The open questions were the power rail, the reset line, the clock and the USB signal.

I also wanted to learn the tool properly, one step at a time, and not blow anything up on day one.

Claude worked through all of it with me. Once the scope was on the network it could pull the captures and do the decoding.

## Earthing it first

A scope's ground clips are not like a meter's black lead. They are all joined together, and they are joined to the metal of the scope. On an earthed scope that makes every clip a direct path to the earth pin of the wall socket. Clip one onto the wrong point of a mains powered board and you have made a short.

So before anything else I wanted to know where my scope's ground really went.

This scope runs from a USB-C power adapter. I measured from the adapter's earth pin to the metal ring of a probe socket and got 1 megohm. That is not an earth connection. The adapter leaves the scope floating.

The scope has a ground terminal on the back for this. I ran a green and yellow lead from it to the ground post of my bench power supply, which is earthed through its cord, and checked the whole path with the meter's beeper.

![A green and yellow wire with a green banana plug on each end, coiled on a desk.](assets/img/scope-earth.jpg "The earth lead. One end goes on the terminal at the back of the scope.")

<p class="callout">Meter first, clip second. Before the ground clip touches a board, measure between the clip and the point it is going onto. If there are volts there, the clip will short them.</p>

What finally made it stick for me:

- **Voltage is a difference.** The scope draws the difference between the probe tip and the clip.
- **The clip is the end that can short.** The tip is behind a large resistance. The clip is a wire to earth.
- **One clip point.** All four clips are the same wire, so they all go on the same ground.

## Setup

![An oscilloscope on a workbench showing a clean square wave, with a probe hooked onto a test terminal on its front panel.](assets/img/scope-bench.jpg "Probe compensation. The scope makes its own square wave for this.")

- **Probe compensation.** Each probe has a small screw that gets trimmed until the scope's test square wave has flat tops. Three were right out of the bag. One needed a turn.
- **Self calibration.** The scope checks itself with nothing plugged in. It passed.
- **A sanity check.** A 9 V battery read 9.46 V on my meter and 9.44 V on the scope.

![The tip of an oscilloscope probe with its hook cap removed and a short ground spring fitted beside the bare tip.](assets/img/scope-tip.jpg "The probe with its hook cap off and the short ground spring on.")

## Driving it from the PC

The scope has a network port and takes plain text commands on it. A short Python script can change a setting, ask for a measurement, save a screenshot, or download every sample behind the trace on screen.

That last one is the important one. This scope has no USB decoder. But the samples are just a list of voltages, so the decoding can happen on the PC.

The deal I made with Claude was simple. It could read the scope freely. It had to tell me before changing a setting, and put the setting back afterward.

## Reading a packet

The panel's board has four labeled test pads underneath: ground, the two USB data lines, and 5 V. With a probe on the D+ pad and the panel idling, this is one capture:

![An oscilloscope screenshot. A yellow trace sits at about 3.3 volts and then switches rapidly between 0 and 3.3 volts for about three microseconds.](assets/img/scope-good-start.png "One packet on D+. One square is a microsecond wide and a volt tall.")

Those pulses are bits. The rules for reading them are short.

- **High or low.** Above halfway counts as high. Below counts as low.
- **One bit lasts 83.33 nanoseconds.** Start at the first falling edge and cut the trace into cells that wide.
- **A change means 0.** USB does not send high for 1 and low for 0. If the line changed since the last cell the bit is 0. If it stayed the same the bit is 1.
- **Every packet opens the same way.** Seven changes and then one cell with no change. That gives the receiver something to lock onto.
- **Numbers arrive smallest bit first.**
- **The end is two low cells** on both data lines.

![Two charts. The top one shows a voltage trace with five bursts labeled PC, PC, Chip, PC, Chip. The bottom one shows one burst cut into cells, each marked high or low with a 0 or 1 beneath, grouped into sync, packet type, address, endpoint and check.](assets/img/scope-decode.png "Top: a wider capture with five packets in it. Bottom: the second packet, cut into cells and read.")

That wider capture holds a whole exchange, 15 microseconds long:

| # | Sent by | What it says |
| --- | --- | --- |
| 1 | PC | Heartbeat, frame 344 |
| 2 | PC | Device 23, endpoint 1: anything to send? |
| 3 | Panel | Nothing new |
| 4 | PC | Device 23, endpoint 2: anything to send? |
| 5 | Panel | Nothing new |

Endpoint 1 is the trackball and endpoint 2 is the stick and buttons. The PC asks each one every 8 milliseconds.

There is [an interactive version of this](../assets/pages/usb-packet.html) where you can hover over each cell and see how that bit was read.

## Both lines at once

USB sends every bit on two wires that move in opposite directions. With a second probe on D- that can be checked.

![An oscilloscope screenshot with a yellow trace and a cyan trace. During each burst the two traces mirror each other.](assets/img/scope-two-lines.png "D+ in yellow and D- in cyan. During a packet, each one drops when the other rises.")

Across 12 packets and 320 bit cells, the two lines were opposite in every single cell. They only went low together at the end of each packet, which is the rule.

## What the timing says

Fitting a steady rhythm to every edge in a packet gives the sender's bit time. The panel's chip came out at 83.34 nanoseconds against a standard of 83.33. That is off by about 0.01 percent. USB allows 0.25.

So on a good start, this chip's USB signal was healthy. Right levels, right timing, right manners.

## Catching a bad start

The fault I was chasing happened in the first second after the chip started. To catch that, the scope had to wait for the chip to wake up and then record for a long time at full detail.

The recipe that worked:

- **Trigger on a long low.** The chip holds D+ low for about 1.7 seconds while it starts. Nothing else on the line does that. A pulse width trigger set to "low for longer than 200 ms" fires only then.
- **A deep record.** 25 million points gives 400 ms at 16 ns a point. That is enough to read every bit of the start-up conversation.
- **Download it.** The 25 million points come over the network in about five seconds.

That is where the fault showed itself. The PC asked the panel to describe itself, and the panel answered with the right number of packets, each with a valid checksum, and about half of them filled with zeros. The rest of that story is in [the panel post](pinball-panel-repair.html).

![An oscilloscope screenshot of a long record. The trace is a solid yellow band with a few narrow gaps near the left side.](assets/img/scope-wide.png "A long record of D+ after one reset, zoomed right out. The narrow gaps on the left are the PC resetting the port to try again.")

One more thing came out of the long records. When the panel gave a bad answer, it did not drop off the bus. Windows reset the port and asked again, several times. Each try was another roll of the dice, which is why the same board could come up working, half working, or unknown on three plug-ins in a row.

## The clock

The last suspect outside the chip was its clock, a small metal can marked 32.768 kHz.

![An oscilloscope screenshot of a clean square wave between 0 and about 3.3 volts.](assets/img/scope-crystal.png "The panel's clock. 20 microseconds a square.")

It measured 30.5173 microseconds a cycle. The nominal figure is 30.5176. Full swing, square edges, half on and half off. Nothing wrong with it.

With that, everything outside the chip had been measured and cleared: the rail, the reset line, both USB lines and the clock. The fault had to be inside.

## What went wrong

- **I assumed the adapter earthed the scope.** It does not. Measure it.
- **The 1X and 10X switch, twice.** Each probe has a slide switch on its body. Bump it to 1X while the scope still expects 10X and every reading is ten times too big. One capture showed a 3.3 V line going past 7 V. It was the switch both times.
- **The probe setting resets.** After the self calibration, and again after I moved the scope, the channels had gone back to 1X. Check before trusting a voltage.
- **Slow sweeps turn the trigger off.** At 50 ms a square and slower, this scope switches to a rolling display and the trigger stops working until roll mode is turned off.
- **Tweezers bounce.** I was resetting the chip by shorting its reset button pads with tweezers. On the scope, one tap was two or three resets.
- **Hand-held probes lie.** Holding a needle on a pad gave me captures where the tip had lifted for a moment. I soldered a header to the test pads to stop that.
- **The header tore a pad off.** Later the soldered header snapped off the board and took one test pad with it. Nothing was harmed, but a header on bare pads needs strain relief.

## What I would change

- Give the scope a fixed address on the network, so the scripts stop needing to be told where it is.
- Start with the short ground spring. The long ground lead picked up about 30 mV of noise that was never on the board.
