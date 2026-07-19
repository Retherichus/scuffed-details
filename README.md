# Scuffed Details!

**Scuffed Details!** is a highly experimental Guild Wars 2 combat meter for the Nexus addon loader. It is a rough by-product of a personal reverse-engineering project, not a replacement for ArcDPS.

> [!WARNING]
> This addon is early, patch-sensitive and not battle-tested. It may show incomplete or incorrect results, stop working after a game update, conflict with other addons, freeze or crash Guild Wars 2. Use it at your own risk.

## Features

- Damage done and damage taken meters.
- Skill, target and damage-source breakdowns.
- Reconstructed condition damage using observed applications, durations and available attributes.
- Skill names and icons resolved through the game client.
- Pet and minion damage attributed to its owner and consolidated under `Damage by Pets`.
- Compact tooltips, expanded player details and short in-memory session history.
- Party/squad filtering, plus an experimental diagnostic mode for all detected players.

## Screenshots

### Video demo

[![Watch the Scuffed Details gameplay demo](images/damage-meter-overview.png)](media/scuffed-details-demo.mp4)

*Click the preview to watch the demo.*

### Damage meter

![Damage Done meter showing player totals, DPS and contribution](images/damage-meter-overview.png)

### Player details

![Expanded player details with skill, target and damage-type breakdowns](images/player-details.png)

### Quick breakdown

![Mouseover tooltip showing skills and attack targets](images/skill-breakdown-tooltip.png)

## Important limitations

- Reconstructed remote condition damage is an estimate, not an authoritative combat-log value.
- Some NPC condition damage cannot be calculated accurately because their attributes are unavailable.
- Internal game functions and layouts can move after patches. Recovery is conservative and may require an addon update.
- The all-player mode is intended for testing and may include players outside your party or squad.
- Session history lasts only for the current game run.

## Installation

1. Install the Guild Wars 2 [Nexus addon loader](https://raidcore.gg/Nexus).
2. Close Guild Wars 2.
3. Copy `scuffed_details.dll` into the Guild Wars 2 `addons` folder.
4. Start the game and enable **Scuffed Details!** through Nexus.

To update, close the game and replace the existing DLL. To uninstall, close the game and remove it.

## Distribution and disclaimer

This is an experimental research snapshot and is not actively maintained. Regular updates, patch fixes and support should not be expected.

The public release contains only the compiled DLL and documentation. If an experienced developer is genuinely interested in continuing the project or developing a broader ArcDPS alternative, they are welcome to contact **Retherichus** to discuss access to the source code. Any sharing remains at the author's discretion and subject to ArenaNet's rules.

Scuffed Details! is not endorsed by ArenaNet, Nexus or the ArcDPS project.

Created by **Retherichus** as part of an ongoing Guild Wars 2 reverse-engineering adventure.
