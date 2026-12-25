<p align="center">
  <img src="https://img.shields.io/badge/version-1.0-2b7fb8?style=flat-square&labelColor=1d1e22" alt="Version 1.0">
  <img src="https://img.shields.io/badge/status-finished-2ea44f?style=flat-square&labelColor=1d1e22" alt="Status: finished">
  <img src="https://img.shields.io/badge/game-US%20version-2b7fb8?style=flat-square&labelColor=1d1e22" alt="US version of the game">
  <img src="https://img.shields.io/badge/runs%20on-Azahar%20%C2%B7%20Azahar%20RF-2b7fb8?style=flat-square&labelColor=1d1e22" alt="Runs on Azahar and Azahar RF">
</p>

# MH3U 60 FPS (Interpolated)

A fan-made patch that shows **Monster Hunter 3 Ultimate** (3DS, US version) at 60 FPS while the gameplay runs like the game capped at 30 FPS. It also fixes the charm tables. For the emulators Azahar (Windows) and Azahar RF (Android).

![The same Hammer attack side by side at half speed: the unpatched game capped at 30 FPS on the left, with this patch at 60 FPS on the right. Both take equally long, the right one is smoother.](docs/images/comparison.webp)

*Two recordings from the same PC, the unpatched game capped at 30 FPS and v1.0, shown at half speed and brightened a little.*

> **v1.0 is the final version.** I'm not planning any updates or new versions. I won't be going through issues or pull requests unless it's something really serious, like a crash that keeps happening or a damaged save. You're welcome to fork it and make your own version.

> **Made with AI.** The code was written by AI assistants. [How it was made](#how-it-was-made) says who did what.

## Install

You need your own copy of the game. Nothing from it is included.

**Before you start**
- **Check your version.** This only works with the US version, title ID `00040000000AE400`.
- **Back up your save.** The charm table fix changes a number in the save file each time you load it. The fix can't be turned off, so skip this patch if you want to keep your current table.
- **Remove other code mods for this game,** especially other 60 or 120 FPS patches. They can overwrite the same parts of the game. Texture packs are fine, as long as they don't need their own cheats or code patches.
- **Don't combine it with NGRP's cheats.** Both charm table fixes change the same routine, which can crash the game, and the FPS cheats conflict too. NGRP needs its cheats, so use one or the other.

**Download:** get `MH3U-60FPS-Interpolated-v1.0.zip` from the **[latest release](../../releases/latest)** and unzip it. It has both the patch and the 60 FPS cheat, and you need both.

### Android, with Azahar RF

1. Copy the `MH3U 60 FPS` folder to your device.
2. Long-press the game, open **Mods**, tap **Add folder** and pick that folder. Turn it on.
3. Leave the built-in "120 FPS" mod off.
4. Add the cheat (below).

### Windows, with Azahar

1. Open Azahar's user folder.
2. Put `code.ips` here: `load/mods/00040000000AE400/exefs/code.ips`
3. Add the cheat (below).

### The 60 FPS cheat

1. Copy `cheats/00040000000AE400.txt` into the `cheats` folder of your Azahar user folder. If a file with that name is already there, don't replace it. Add the `[60 FPS]` lines to it instead.
2. Open the game's cheat list and turn on **60 FPS**. It's off at first.

### First start

Start the game normally and load your save from the title screen. Don't use an old save state, because it brings the unpatched code back.

**To uninstall,** turn the mod and the cheat off, or delete both files.

## How it works

The game runs in steps. In each one it moves the hunter and the monsters, checks hits and reads the buttons.

**At 60 FPS without this patch, the game takes 60 steps a second.** Some parts of it can't handle that. In my tests, the Lance dash used up stamina twice as fast as at 30 FPS.

**This patch holds the game at 30 steps and adds a picture between them:**
1. The game makes a normal step.
2. The patch shows a picture halfway between the last step and the new one.
3. Then it shows the new step itself, without running the game again.

This is called frame interpolation. The halfway picture is drawn by the game from its own 3D models and camera. It isn't AI frame generation, which guesses a picture from two finished ones.

**The price:** a new pose is fully visible 1/60 of a second later than in a game that really runs at 60. Compared with the unpatched game at 30 FPS, there's no added delay at a steady 60 FPS (simulated).

**Is 30 the original speed?** Not exactly. It's the base I chose. The game's own frame limit is 3000, so it has no 30 FPS cap, and a real 3DS isn't locked to 30.

So things that count per step, like Lance stamina, last longer with this patch than on a real console. Things that follow real time shouldn't be affected.

The full explanation, with every place the patch changes, is in **[docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md)**.

## What's in the patch

| Part | What it does |
|---|---|
| **60 FPS** | Halfway pictures for the hunter, weapons, monsters, companions and camera |
| **Things that would shake** | Health bars, names, markers, the sun, fish, arrows, shots and most effects are placed to match the halfway picture |
| **Steadier picture timing** | Finished pictures reach the screen at a more even pace |
| **Charm table fix** | The original game keeps a character in one of 17 charm tables forever, so some charms can never drop. Loading your save from the title screen now moves you to another table about 9 times out of 10. Charms you already own don't change |

The charm table fix is part of the same file and can't be turned off separately.

## Known issues

- **Weapon trail:** during a swing, the faint trail can sit slightly ahead of the blade in every second picture. The blur trail may also fade faster than in the unpatched game at 30 FPS.
- **Some effects:** a few, such as the flames on a fireball, can be slightly out of place in every second picture.
- **Very fast turns:** a part that turns very far in one step can look too thin for a single picture.
- **Sudden changes:** when something appears or changes, a single picture can look slightly off.
- **Skipped pictures:** now and then one is lost. On the test PC it was about one every 6 seconds.
- **If your device can't hold 60 FPS,** button presses can take a little longer to show than in the unpatched game at 30 FPS.

## What was tested

Tested by one person on two devices: an AYN Thor Max (Azahar RF) and a Windows PC (Azahar 2127.1.1).

| Test | Version | Result |
|---|---|---|
| Two quests on the Thor, 4x resolution, one of them with a texture pack | v1.0 | 100% speed, median 60 FPS, lowest 5 seconds 56 FPS, no crash |
| The same Hammer attack recorded on the PC, once in the unpatched game capped at 30 FPS and once with the patch | v1.0 | Same moves, speed within 1% |
| 60 seconds of running and turning the camera on the PC | Earlier | 59 or 60 FPS in every reading, 0.3% of pictures shown twice |
| Full hunts, on the PC (land and under water) and on the Thor | Earlier | No problems during the hunts. One crash at the title screen afterwards, fixed in v1.0 |
| Saving and loading | v1.0 | Works |

**Not tested**
- **Multiplayer,** online or local. Treat it as unsupported.
- **A real 3DS.** This was only made for and tested on emulators. Some timing also differs from a real console, see [How it works](#how-it-works).
- **The whole game.** Not every weapon, monster, quest and cutscene was tried. Save regularly.
- **120 FPS.** Don't combine this patch with a 120 FPS mod or cheat.
- **v1.0 on Windows** was only tried briefly. The longer PC tests used the versions before the last crash fix.

Three graphics cheats were on during testing: **Disable FSAA v2**, **No Dithering** and **Remove Bloom**. They aren't needed and aren't included.

## Something not working?

First check that both the mod and the 60 FPS cheat are on, that you have the US version, and that you didn't load an old save state.

Smaller problems will most likely not get an answer or a fix. For a serious one, open an issue and say what you were doing and which device and Azahar version you use. Attach Azahar's log file from that session. After a crash, copy the log before you start the emulator again. The log can contain folder names from your device, so check it first.

## How it was made

I want to be open about this: **I didn't write the code myself.**

- **AI assistants** (Claude by Anthropic and Codex by OpenAI) studied the game's code, wrote the patch and its tests, checked each other's work, and wrote most of this page.
- **I** decided what to build, played and recorded the test hunts, reported what looked wrong and approved each version before it was installed.
- **No human expert has reviewed the code.** The reviews were done by separate AI sessions.
- **The build scripts aren't in this repository.** Every changed place is listed in [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md#every-change-in-the-file), so you can check the file yourself.

**File check:** SHA-256 of `code.ips` v1.0:

`ef97b8e2258d117db2ccb0d5ce1acb24fb3243b068affd76d98724626d899e14`

## License

[MIT](LICENSE). It covers the patch and these texts, not the game.

## Legal

An unofficial fan project, not affiliated with or endorsed by Capcom or Nintendo. Monster Hunter is a trademark of Capcom.

It includes no game files. The patch is about 4 KB and holds only the changed places. Most of that is new code, and a small part is the game's own instructions in a new order or place.

## Credits

- **[Azahar](https://github.com/azahar-emu/azahar)** and **[Azahar RF](https://github.com/rfandango/azahar-rf)**: the emulators this runs on.
- **[mh3u-patches](https://github.com/fadillzzz/mh3u-patches)** by fadillzzz: the idea behind the charm table fix.
- **[Unicorn](https://github.com/unicorn-engine/unicorn)**, **[Capstone](https://github.com/capstone-engine/capstone)** and **[Keystone](https://github.com/keystone-engine/keystone)**: the tools used to run, read and assemble the game's code for the tests.
- **[Claude](https://claude.com/claude-code)** (Anthropic) and **Codex** (OpenAI): the AI assistants.
- The layout of this page was inspired by [MH3U Revival](https://github.com/Matt-Wood-23/mh3u-revival), which brings online play back to the Wii U version.
