# Scuffed Details!

**A WvW damage meter, squad boon table and fight logger for [Nexus](https://raidcore.gg/Nexus).** It does not need ArcDPS, and it is not a finished replacement for it.

![Damage window ranking five players](images/meter.png) ![Hover view listing top skills and attack targets](images/hover.png)

> [!WARNING]
> **Super work in progress.** It reads the game directly, so a game update can stop it working until a new build is out. Numbers may be wrong, and it can conflict with other addons, freeze or crash Guild Wars 2. Use it at your own risk.

## Read this first

- **Early and rough.** Things will break, change and move around.
- **The UI is placeholder** for now, including what you see in these screenshots.
- **WvW only.** It will likely not work for PvE raids, phases and the like. PvE support is not planned.
- **Close to ArcDPS where it counts.** In test fights your own damage, boons, cleanses, casts and weapon swaps match. Full squads are still being checked.
- **Condition damage is simulated.** The addon works out the ticks itself from the conditions on each target. It might show a small difference compared to ArcDPS, as I account for some things differently.
- **Logs record only what Elite Insights, LogCombiner and AxiBridge need** for WvW reports.

## Why this exists

Earlier this year, an ArcDPS update removed individual combat timers. People kept coming to me asking if I could do something about it. I still don't know why so many of them asked me (do I look like I know what I'm doing?), but I figured it was worth a shot. I've been working on it on and off for months since.

Instead of building on top of the existing ArcDPS API, I made my own DPS meter from scratch. I chose Nexus because I think it's simply the better framework: addons can be loaded, updated and reloaded without restarting the game. Also, Nexus Delta is the sexiest man alive.

## Download

Get `scuffed_details.dll` from [Releases](../../releases).

1. Install [Nexus](https://raidcore.gg/Nexus).
2. Put `scuffed_details.dll` in `Guild Wars 2\addons`.
3. Start the game, load **Scuffed Details!** in the Nexus library, and open its settings from the quick access icon or your Nexus keybind.

**Updates:** when the game starts, the addon checks `output.rethl.net` and installs a newer build if there is one. You can turn this off under Settings, "System".

## Meter windows

- One stat per window: damage, healing, down contribution, cleanses, strips, revives, crowd control, downs, deaths, kills and more.
- Hover a row for a quick look, click it for the full breakdown.
- Squad boon table with the game's own icons.
- Six looks, window grouping and a Move mode with grid snapping.
- Fight history, DPS clocks, and filters for NPC and siege damage.
- Import your ArcDPS stat windows and boon table, including where they sit.

## Breakdown

Four categories: Damage, Support, Takedowns & CC, and Survival. The pictures show a mock fight.

![Damage overview with timeline, top skills and targets](images/details.png)

![Deaths and downs recap with every hit leading to the drop](images/recap.png)

![Tag distance and time spent with the commander](images/positioning.png)

## Profiles

Save your windows, positions, looks and boon table, or start from one of six WvW presets.

![Profiles page with a saved layout and six WvW presets](images/profiles.webp)

## WvW fight logs

Fights are saved as ArcDPS-style `.zevtc` files, one folder per character, under `addons\ScuffedDetails\logs` unless you pick another folder. Out of the box a fight is saved when your squad has at least 10 players and is at least half of the friendly players, there are at least 10 enemies, and it lasts at least 15 seconds.

![Log settings](images/logs.png)

## Anime FX

Optional mascots that react to spikes, kills, downs and deaths. Off until you switch it on.

![Mascots reacting to a test fight](images/anime-fx.webp)

![Anime FX settings with a live preview and themes](images/anime.webp)

[Skin Studio](https://output.rethl.net/addons/scuffed_details/studio/)

## Healing, including Healing Stats users

> [!IMPORTANT]
> **Already running the ArcDPS Healing Stats addon?** Scuffed Details and Healing Stats can't both be connected to the same healing server: it only accepts one connection per account, and both addons connect as you. Turn healing sharing off in one of them (in Scuffed Details: Settings, "Logs and healing", Healing).

You always see your own healing. Seeing squadmates' healing needs **healing share**, and you choose the server when you turn it on:

| Server | Who you share with |
|---|---|
| Healing Stats server (recommended) | ArcDPS Healing Stats users on its default server, and Scuffed Details users who pick it |
| Scuffed Details server (`rpc.rethl.net`) | Scuffed Details users who pick it |

Healing share sends your account name, combat instance ID, healing events and fight timing to that server. Nothing is sent unless you turn it on. Change it later under Settings, "Logs and healing".

## Known limits

- Full squads and large siege fights need more testing.
- No missile or breakbar events, and nothing for PvE phases or encounter analysis.
- Some NPC condition damage cannot be calculated because the NPC's attributes are not available.
- Squad healing covers only squadmates who share on the same server.
- Fight history lasts only for the current game run.

## Feedback

Tell me what you were doing and what went wrong, on Discord (`retherichus`). For a wrong number, attach the `.zevtc` from that fight.

## Source, contributing and disclaimer

This repository holds the compiled releases and documentation, not the source code. If you want to contribute, carry the project on or build a broader ArcDPS alternative, contact me about source access. I decide case by case, and ArenaNet's rules still apply.

Scuffed Details! is not endorsed by ArenaNet, Nexus, the ArcDPS project or the Healing Stats project.
