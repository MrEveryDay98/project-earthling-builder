# Project Earthling builder

A web page that turns your own copy of EarthBound Beginnings (*Mother*, NES) into a
Game Boy Color ROM.

- **Bring your own game.** You need your own legally owned copy of EarthBound Beginnings
  (USA, Europe), the Virtual Console version. The page shows its checksum. The Famicom
  version of *Mother* doesn't work.
- **Nothing is uploaded.** The page does all its work in your browser, and it can't connect
  to the internet. Your game stays on your device.
- **No ROMs here.** This repository and the page contain no ROMs and nothing taken from the
  game. Please don't ask for any; none can be provided. Please don't share the ROM you build.

To use it, open [the page](https://mreveryday98.github.io/project-earthling-builder/), drop in your game, choose how the screen flashes, and press Build
ROM. You can also download `index.html` and open it on your computer without the internet.

**Photosensitive epilepsy:** the original flashes the whole screen fast in some battles and
scenes. The page can replace these flashes with slow, pale ones, but they haven't been tested
with any medical standard.

The page has been tested in Chromium and WebKitGTK. The finished ROM hasn't been tested on a
real Game Boy Color; play it in an emulator.

This is a fan project. It is not connected with, or endorsed by, Nintendo.

## Controls

| Button | Action |
|---|---|
| D-pad | Walk |
| A | Talk, check or open; confirm a choice |
| B | Answer no; hold to walk faster, or to print messages faster |
| Start | Open the command menu; finish a name; skip the intro |
| Select | Open the town map |

## Source

The page is made by `web/build.py` in
[project-earthling](https://github.com/MrEveryDay98/project-earthling), which has the
converter, the game's engine and notes on how they work.

## Licence

Project Earthling's own code in the page is under the [MIT licence](LICENSE). It doesn't cover
the game, or ROMs built from it: those belong to their owners. The other parts of the page,
listed below, have their own licences.

## Credits

The page includes [Pyodide](https://github.com/pyodide/pyodide) 0.29.5, a version of Python for
the browser, unmodified. It is under the Mozilla Public License 2.0; the text is in
[LICENSES/pyodide-MPL-2.0.txt](LICENSES/pyodide-MPL-2.0.txt), and the source is at
https://github.com/pyodide/pyodide.

It also includes parts of [Python](https://www.python.org/) itself, under the licence in
[LICENSES/python-PSF.txt](LICENSES/python-PSF.txt). The game's engine was compiled with
[GBDK-2020](https://github.com/gbdk-2020/gbdk-2020).
