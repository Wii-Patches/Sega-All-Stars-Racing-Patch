# GameCube controller for Sonic & SEGA All-Stars Racing (Wii)

Plug a GameCube controller into **port 1**. The pad shows up to the game as a Classic Controller,
which the game already supports (`ControllerWii::ConvertPadData`, extension type 2), so the rest of
the game's controller code is untouched.

**Status: works in Dolphin** on USA and Europe, both through the ISO patcher and the Gecko code:
title screen, menus (D-pad, stick, A/B), name entry, Mii select and driving (gas, steering), with no
Wii Remote and with a bare Wii Remote connected. Every button and both sticks were checked through
Dolphin's emulated GameCube pad on the real Serial Interface path. Not yet tried on a console.

## Using it
Download **Sega-All-Stars-Racing-ISO-Patcher** for your system from the
[Releases](https://github.com/Wii-Patches/Sega-All-Stars-Racing-Patch/releases) page, open it and drop
in your disc image (.wbfs, .iso or .rvz) or `main.dol`. A .wbfs/.iso is patched in place and the original
is kept as `<name>.bak`; an .rvz is written out as a new .wbfs. Wiimms ISO Tool is bundled.

The Gecko codes in `gecko/` (one per region) do the same thing for loaders with cheat support or Dolphin.

## How it works
The game polls controllers through `WPADProbe` and `WPADRead`, and never links the PAD library.
Two hooks (`src/gcpad.c`, `src/hooks.S`), approach from Barrel Blast Patch / ACCF gcpad:

| Hook | Site | What it does |
| --- | --- | --- |
| probe | `WPADProbe` entry | Drives the Serial Interface's auto-polling for port 1, then reports a Classic Controller on channel 0 while a pad is plugged in |
| read | `WPADRead`, after the status copy | Writes the pad into the game's status buffer as a Classic Controller sample; a real Nunchuk or Classic Controller is never overridden |

## Controls
GameCube A/B/X/Y/L/R/D-pad/sticks map to the same Classic Controller inputs, Z is ZR, Start is +.

## Building
Needs devkitPPC and your own `main.dol` at `dols/R3RE8P.dol` (USA) or `dols/R3RP8P.dol` (Europe), not included.

    python3 build.py --gecko gecko/R3RE8P.txt     # compile hooks, write the Gecko code
    python3 patch_dol.py dols/R3RE8P.dol main.dol # or patch a main.dol directly
    python3 build.py --prebuilt                   # refresh tools/prebuilt/R3R.json for the ISO patcher

The USA and Europe discs share one byte-identical `main.dol`.

`anchors.py` resolves addresses by matching code, so other regions can be added by dropping their
`main.dol` into `dols/`. The Gecko code keeps its state at 0x80002FC0 (top of the loader's code-list
window); the DOL patch keeps it at 0x80002800. Don't combine the Gecko code with the DOL patch; they are the same hooks.

Copyright (c) 2026-2027 quatric


---

## Contact

- Discord: https://discord.gg/GDsUqK498S

## Crash reports

If the patcher crashes or shows an error message, an anonymous report goes to the developer's [Sentry](https://sentry.io) so the problem can be fixed: what went wrong and where in the program, this build's name, the operating system and Python versions, and the last lines of the window's log. Disc image names are kept; folders, user names, addresses and anything you typed are not. Sentry's servers note the country and city a report comes from; the address itself is not stored. Nothing is sent while everything works.

It uses only Python's standard library, runs in the background and gives up after a few seconds, so it can't get in the way of patching. To switch it off, set the environment variable `DO_NOT_TRACK=1` (or `NO_CRASH_REPORT=1`) before opening the patcher, or create an empty file called `.wii-patches-no-crash-report` in your home folder. The code is `tools/crash_report.py`.
