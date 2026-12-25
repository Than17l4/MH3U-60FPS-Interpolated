# How the patch works

[Back to the main page](../README.md)

This page explains everything the patch does. The first half is in plain language. The second half has the technical details and every address.

- [Why not just a 60 FPS cheat?](#why-not-just-a-60-fps-cheat)
- [The idea](#the-idea)
- [When there is no halfway picture](#when-there-is-no-halfway-picture)
- [Buttons and delay](#buttons-and-delay)
- [What else had to be fixed](#what-else-had-to-be-fixed)
- [The charm table fix](#the-charm-table-fix)
- [Every change in the file](#every-change-in-the-file)
- [How it was built and checked](#how-it-was-built-and-checked)

## Why not just a 60 FPS cheat?

The game has no 30 FPS cap of its own. Its built-in limit is 3000, and in my tests on Azahar and Azahar RF it ran at 60 FPS even without a cheat. A 60 FPS cheat only sets that limit to 60. Either way, the game takes twice as many steps a second as at 30 FPS. It makes many movements smaller to match, but not all of them. Whatever it misses happens too fast or too often:

| What | At 60 steps a second | How I know |
|---|---|---|
| Lance dash | Used up stamina twice as fast | Measured in recordings |
| Light Bowgun scope | Turned twice as fast | Measured in recordings |
| Checks for hits | Happen twice as often | Read in the code |
| Random choices of monsters | Are made twice as often | Read in the code |

Fixing these one by one is possible, but there's no clear end to the list. So this patch holds the game at 30 steps, the speed I used as the reference. [A real 3DS isn't locked to 30](../README.md#how-it-works), so some timing differs from the console.

## The idea

You still switch on the 60 FPS cheat. It holds the game at 60 rounds a second, and that's how the patch was tested. The patch then decides what happens in each of those 60 rounds:

| Round | Does the game take a step? | The picture it builds |
|---|---|---|
| 1 | Yes | Halfway between the last step and the new one |
| 2 | No | The new step |
| 3 | Yes | Halfway again |
| 4 | No | The new step |

![One round of the main loop has five parts: run a game step if one is due, build a picture, start drawing, wait, show the picture. After a game step the picture is halfway between the last two poses, otherwise it is the new pose.](images/technical.svg)

For the halfway picture, the patch takes the last two poses of every body part and uses the average. The camera gets the same treatment.

The game already had most of what this needs. Its models have room to keep an older pose, and its camera code can blend two views. The game uses the first only for background characters and other hunters, and never uses the second. The patch puts both to work.

Because hits, damage, timers and monsters still run in those 30 steps a second, the patch isn't meant to change any of them compared with the game capped at 30 FPS.

## When there is no halfway picture

An average isn't always right. In these cases the patch shows the new pose right away:

- something jumps a long way in one step
- a whole body turns about 90 degrees or more in one step
- the camera cuts to another place
- something wasn't on screen in the picture before

A weapon and the hunter holding it are always treated the same way, so they stay together.

Single body parts have no such limit. If one turns very far in a single step, as in some fast swings, it looks too thin in that one halfway picture.

## Buttons and delay

- **Reading the buttons:** the patch reads them at the moments the unpatched game at 30 FPS would. In the simulated tests at a steady 60 FPS, every press arrived in the same step.
- **Compared with the unpatched game at 30 FPS:** no added delay at a steady 60 FPS (simulated).
- **Compared with a game that really runs at 60:** a new pose is fully visible 1/60 of a second later, because the halfway picture comes first.
- **If your device can't hold 60 FPS:** a press took about 8 to 25 milliseconds longer to show than in the unpatched game at 30 FPS (typical values, simulated).
- **After a long freeze:** a press can land one step earlier or later than without the patch. In simulations, a freeze of 55 milliseconds or more could in rare cases change which finishing move the Hammer spin ends with.

## What else had to be fixed

Everything on screen has to match the halfway picture. If something doesn't, it seems to shake. These were found in test recordings and simulations and fixed one after the other:

| Problem | Cause | Fix |
|---|---|---|
| Clock, bars and name plate jumped | They were placed for the new camera, not the halfway one | They now follow the camera of each picture |
| The sun jumped | The game draws it right in front of the camera | Same fix, for the six parts of the sun |
| Fish, arrows, bowgun shots and the red arrow over the hunter jerked | Only models with joints were averaged | Simple models are now averaged too |
| Names, markers and the quest icon shook | They were always drawn at the newest place | They're drawn in the middle of their last two places |
| Most sparks, mist and other effects shook | Same reason | They're drawn half a step earlier in halfway pictures |
| The launch video flickered | The game keeps two video pictures and showed the wrong one | The picture is now shown twice instead |
| Short drops in smoothness about every 6 seconds | Some pictures were handed over too late for the screen | The game hands over the finished picture first and starts the next drawing work at a better moment |
| A rare crash at the title screen | The patch used a text object the game had already deleted | It now checks that the object is still there |

The last one was a mistake in this patch, not in the game. It happened once, after the first full hunt on the Thor, and v1.0 contains the fix.

## The charm table fix

This has nothing to do with 60 FPS. It fixes a fault in the original game.

- The game makes random numbers with a simple formula: `new = old × 176 mod 65363`. Starting from any number, it runs in a circle and never leaves it. There are exactly 17 such circles, and these are the 17 charm tables players know.
- The number that decides your charms is stored in your save, so a character always stays in the same circle. Some charms aren't in it and can never drop.
- Five of the circles are very short. These are the "cursed" tables.

The patch adds 2 to that number each time you load your save from the title screen. In a test of every possible number, about 92% of loads led to another table, and less than 1% to a cursed one.

**Good to know**
- The game saves by itself right after loading, so the new number is kept even if you don't save.
- Charms you already own don't change.
- Don't combine it with another charm table fix. The one in NGRP's cheats changes the same routine, which can crash the game.
- The same number is also used for other small random things, such as some effects. They get different random numbers too, as they do in normal play.

## Every change in the file

`code.ips` changes 45 places, 3,860 bytes in all. Addresses are for the decompressed code of the US version, which starts at `0x100000`. An address in the IPS file is the address below minus `0x100000`.

| Part | Address and length in bytes |
|---|---|
| **Main part:** 30 steps, halfway pictures, camera, buttons | `0x100044` 4, `0x258F2C` 4, `0x25931C` 4, `0x25932C` 4, `0x4EAF5C` 4, `0x4EC82C` 4, `0x4ED6D8` 4, `0x543354` 4, `0x85D2C0` 4, `0x85ED50` 4, `0x864310` 4, `0x87F238` 4, new code `0xAFF5D0` to `0xAFFED3` |
| **Clock, bars and name plate** | `0x3E6F2C` 4, new code `0xAFFED4` 216 |
| **Sun** | `0x19ABA0` 8, `0x1A4FB0` 20, `0x1A5F4C` 4, new code `0x85D2C4` 332 |
| **Handing over pictures first** | `0x98E33C` 84, `0xAFFFAC` 24 |
| **Fish, arrows and other simple models** | `0x196C0C` 4, new code `0x85D410` 72, `0x85D474` 172, `0xAFFFC4` 48 |
| **Effects, names and shots** | `0x2959A4` 4, `0x3FEA1C` 4, `0x49E450` 4, `0x513F84` 4, `0x5144EC` 4, `0x94C19C` 4, new code `0x2CAAE4` 324 |
| **Launch video** | `0x8654B4` 4, new code `0x2CAC28` 44 |
| **Quest icon and markers** | `0x237870` 4, new code `0x2CAC54` 24 |
| **Better moment for the drawing work** | `0x258EB0` 20 |
| **Charm tables** | `0x2C025C` 44 |
| **Title screen crash** | new code `0x2CAC6C` 28, plus one changed instruction at `0xAFF9E4` |

**Where the new code sits**
- Most of it is in unused space at the end of the game's code.
- The part from `0x2CAAE4` replaces a routine that the game contains twice. Its only caller now uses the other copy.
- The part from `0x85D2C4` sits in the game's old code for drawing background characters at half rate. The patch jumps over that code, so it's no longer used.

The patch also uses 64 bytes of memory right behind the game's own. The change at `0x100044` makes the game clear them at startup.

## How it was built and checked

AI assistants (Claude and Codex) did the technical work, and one person played the tests. [The main page](../README.md#how-it-was-made) says who did what.

1. **Reading:** the AI read the game's machine code to find the main loop, the drawing code, the camera and the button code.
2. **Trying it out in a simulation:** parts of the real game code ran in a processor emulator (Unicorn), first with small test scenes and later with 19 save states from real play.
3. **Building:** the patch file is made by scripts, always from the original game code.
4. **Checking:** each new version had to pass its own tests and a set of 60 tests for the main part. Other AI sessions then reviewed it and tried to find mistakes. They did find some, and those were fixed.
5. **Playing:** only then was it installed, played and, for many of the fixes, recorded and measured.

**Please keep in mind**
- "Simulated" means the game's code ran in a test on a PC. It isn't the same as playing.
- Simulations and 19 save states can't cover a whole game. The title screen crash got through all of these tests and only showed up in play.
- The build scripts and tests aren't in this repository.
