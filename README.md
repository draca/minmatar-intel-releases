# Minmatar Intel

An intel tool for EVE Online. It reads the game's chat logs and turns intel channels into alerts and a live map.

**[Download the latest version](https://github.com/draca/minmatar-intel-releases/releases/latest)**: a single `.exe` for Windows 10 and 11, nothing to install. Windows SmartScreen may warn because the exe isn't signed: More info → Run anyway.

![The intel map: Delve with hostile reports, kills, named pilots and your characters, and the details of a clicked system](images/map.png)

## What it does

- **Chat monitor**: every message from your open channels, with a sound per channel and cooldowns.
- **Intel channels**: systems, ships, gates, movement, counts, keywords and questions are recognised and highlighted; character names via ESI.
- **Where you are**: your characters' systems from their Local logs, and jumps from them to everything reported.
- **Alerts**:
  - proximity alert for intel within N jumps
  - kill alert for zKillboard kills nearby
  - a watch list for specific ships, ship classes or characters
- **Map**: all of known space, coloured by fresh intel, with kills, named pilots and your characters. Click a system for details. Shown on its own or beside the messages.
- **zKillboard**: live kills on the map, and whether pilots named in intel are active.

Settings are saved in `%APPDATA%\Minmatar Intel\`.

This repository only holds the releases.
