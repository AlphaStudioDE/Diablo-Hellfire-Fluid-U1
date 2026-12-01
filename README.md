# Diablo Hellfire Fluid U1

After getting Doom 3 and Retro working on the Snapmaker U1, I wanted to see how the original Diablo would feel on the same little screen. That turned into a portable USB game for **Diablo and Hellfire**, with controller navigation and an on-screen keyboard for naming your character.

I wanted to be able to sit down with a pad and play without reaching for a keyboard. DevilutionX handles the game and its native controller controls. The U1 port brings its picture to the printer’s display and puts the character-name keyboard under the same controller.

[Download Diablo Hellfire Fluid U1 v0.1.0 LAB](https://github.com/AlphaStudioDE/Diablo-Hellfire-Fluid-U1/releases/tag/v0.1.0-lab)

## What goes on the flash drive

Extract the ZIP and copy the **`Diablo + Hellfire`** folder to the flash drive. Put the files from your own copy of the game **in that folder, beside `fluid-game.json`**.

| From a GOG installation | Filename to copy |
|---|---|
| Main `Diablo` folder | `DIABDAT.MPQ` |
| `Diablo/hellfire/` | `hellfire.mpq` |
| `Diablo/hellfire/` | `hfmonk.mpq` |
| `Diablo/hellfire/` | `hfmusic.mpq` |
| `Diablo/hellfire/` | `hfvoice.mpq` |

Use the full `DIABDAT.MPQ` from the main installation folder. Some GOG subfolders have a zero-byte file with the same name. The package includes DevilutionX’s support archive `devilutionx.mpq`. See the [complete USB setup guide](USB-SETUP.md) for the final folder layout and controls.

**Requires a Fluid build with portable USB Games support and the Mali runtime.** With the printer idle and Root Access enabled, open **Fluid Labs → Games → Add game → Diablo + Hellfire → Use this folder → Play from USB**. The game appears as one entry. Use the game’s **Quit Game** option to return to Fluid.

## On the U1

<img src="screenshots/diablo-difficulty-u1.png" width="480" height="320" alt="Diablo difficulty selection captured from the Snapmaker U1">

<img src="screenshots/hellfire-gameplay-u1.png" width="480" height="320" alt="Hellfire gameplay captured from the Snapmaker U1">

Both images were captured from the physical U1 display path. In the LAB tests I used a virtual controller to navigate the menus and name a character. A later interactive session with a physical DualSense ran on the U1 and returned to Fluid when closed. The USB path in these tests was a private test mount. A longer run from a physical flash drive and audible USB sound still need verification.

If you try it, I’d like to know which controller you used and whether you played Diablo or Hellfire.

— Damian Borkowski

Thanks to Paweł Jarczak and the Fluid U1 project, and to the authors of [DevilutionX](https://github.com/diasurgical/DevilutionX). This is a free, non-commercial LAB release. See [Third-party notices](THIRD-PARTY.md).
