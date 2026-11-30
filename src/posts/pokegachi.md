---
title: "PokeGachi: A Pet That Lives in the Catcher"
date: 2026-11-29
description: "A small virtual pet game inside my Pokemon GO Plus+ clone. Real spins feed it, real catches bring it opponents, and it wanders around the screen while it waits."
tags: ["sw", "hw"]
chips: ["nRF52840", "Adafruit CLUE", "Pixel art", "Game"]
read: "6 min read"
thumb: assets/img/gachi-thumb.jpg
lead:
  src: assets/img/gachi-lead.jpg
  alt: "The PokeGachi logo, a small fox in an open ball, above four screens from the game: the pet on a meadow, the pet chasing a butterfly, a battle, and the menu"
  caption: "The logo, and four screens from the game. The screens are drawn by the same code that runs on the board."
specs:
  - ["Board", "Adafruit CLUE"]
  - ["Screen", "240x240 color"]
  - ["Controls", "2 buttons"]
  - ["Creatures", "14, in 6 lines"]
  - ["Art size", "110 KB for the whole pack"]
  - ["Packs per build", "up to 4"]
  - ["Battery cost", "<span class=\"todo\">[NOT MEASURED]</span>"]
parts:
  - "The CLUE catcher from the last build"
  - "Nothing else. It is all firmware."
files:
  - "<a href=\"https://github.com/mallek/nRF52-go-plus-plus-backup-\">Firmware, with the game and the pack tools</a>"
  - "<a href=\"https://www.reddit.com/r/PokeGachi/\">r/PokeGachi</a>"
  - "<a href=\"https://pixelfrog-assets.itch.io/pixel-adventure-1\">Pixel Adventure by Pixel Frog (the look the creatures are based on)</a>"
---

## The Goal

The [CLUE catcher](clue-go-plus-clone.html) sits in a pocket and presses its own button. It works, and that is all it does. It has a color screen and two buttons, and most of the time the screen shows three counters.

I wanted the screen to be worth looking at. So the catcher got a pet.

![Three screens side by side: the pet wandering on a meadow, chasing a butterfly, and hopping after a catch](assets/img/gachi-pet.gif "Wander, play, and the hop it does when the catcher lands a catch.")

## The rules

The game runs on what the catcher is already doing. There is no clock and nothing to check in on.

- **A PokeStop spin earns a berry.** The pantry holds 10.
- **A catch brings an opponent.** Up to 5 can wait.
- **The first catch after you turn the game on brings the pet.**

The pet has three tracks: Nutrition, Happiness and Experience. Feeding spends a berry. Playing raises Happiness. Winning a battle gives Experience. Fill all three and the pet can evolve. Fill them again on its final form and it retires to the sanctuary, and a new one arrives.

Three rules I would not bend:

- **Nothing decays.** The pet never gets hungry, sick, or sad because you were busy. Leave it for a month and it is exactly where you left it.
- **It is off until you turn it on.** Off, the catcher behaves as if the game was never there. Turning it off again keeps the pet.
- **It never wakes the screen for fun.** A catch with the screen dark stays dark. The battery rules from the catcher still win.

## The pet on the screen

With the game on, the home screen is a small stage. The pet stands, bobs, and walks to a new spot whenever the screen is lit.

It also reacts to the catcher:

![Three screens: the pet hopping with hearts, flopping over with stars, and a berry landing beside it](assets/img/gachi-reactions.gif "Catch, flee, spin.")

- **Catch:** a hop, with hearts.
- **Flee:** it flops over, sees stars, and gets back up.
- **Spin:** a berry lands beside it.
- **Something nearby:** a small jump and a `!`.

When the phone disconnects, the meadow goes to night and the pet falls asleep. When the game connects again, it wakes up with a hop. Evolving flickers between the old shape and the new one before it settles.

![Three screens: the pet asleep at night, waking up, and flickering into its next form](assets/img/gachi-life.gif "Asleep while disconnected, awake again, and an evolve.")

### Play

Play is a five second chase in one of four scenes, picked at random. The scene it played in last becomes its home until the next play.

![Three screens: the pet chasing a beach ball, a falling leaf, and a firefly](assets/img/gachi-play.gif "A beach ball on the beach, a leaf in the forest, a firefly at the night camp. The meadow gets a butterfly.")

### Battle

Battles are fire, water, grass. Button B moves the pick, button A throws. First to two rounds wins.

![Three screens: the game menu, a battle pick, and a won round](assets/img/gachi-screens.png "The whole game runs on two buttons: B is next, A is select.")

## The creatures

The game ships with its own creatures. There are 14 of them in 6 families, and every one has a rare second color.

![A grid of 14 small pixel art creatures with their names](assets/img/gachi-critters.png "The Critters pack. Stone, shell, ooze, radish, plant, and feather.")

I designed them and had an AI image tool draw the sheets. The look is based on Pixel Adventure, a free art pack by Pixel Frog. The finished art is free to reuse, the same as the pack it leans on.

The image tool does not draw real pixel art. It draws a picture of pixel art, where the "pixels" are not square and do not line up. A script snaps each sheet back onto a true grid and cuts out the frames. Then I check every family side by side, because the tool also ignores the size you ask for.

## Packs

The creatures are not in the code. They come from a pack: a folder with one table and some art.

```
[[creature]]
id = 1
name = "PEBBLIT"
care = 5
evolves_to = 2
```

The table says who exists, how much care fills a track, and what each one turns into. The firmware plays whatever packs were built into it, up to four, and each pack is its own game with its own save.

This is the part I like most. Anyone can make a pack out of anything, and nobody needs to touch the game code to do it. It also keeps the public project clean: it ships only art that it is allowed to ship.

## Building it without the board

Flashing a board to see if a hop looks right is slow. So the drawing code also builds on the PC, where it writes every scene out as a picture or a GIF. Every animation in this post was made that way. They are the real thing, not mockups.

![Three photos of the catcher's screen: a white ghost creature after playing, in a battle, and eating a berry](assets/img/gachi-device.jpg "And the same code on the board. This pet is a WISPIE.")

The rules are tested the same way. Feeding, evolving, saving and the menu are plain logic with no hardware in it, and they have tests that run in seconds.

## What went wrong

- **Saving made the buttons lag.** Writing to flash takes a moment, and at first every Feed and Play saved right away. Each press felt sticky. Now the game saves when the screen goes dark, with a timer as a backstop.
- **The first art could not be shared.** I started with fan-made sprites whose licence does not allow that. That is where packs came from.
- **The pet was too small.** Tall hop frames forced the whole sprite to shrink to fit the stage. The stage now lifts the pet itself for a hop, so the art can stay big.

<p class="callout">Decide what the pet is never allowed to do before you decide what it does. "Never nags" and "never wakes the screen" shaped everything else.</p>

## What I would change

- Branching evolutions, so one creature can become one of two. The bird family is first in line.
- Measure the battery with the game on.
- More things to play with.
- A taller screen. A smaller board with a 1.47 inch display is next, and the pet gets more room.
