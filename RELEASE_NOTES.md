# Scuffed Details! 0.2.5

**Super work in progress.** A WvW damage meter, squad boon table and fight logger for Nexus. It does not need ArcDPS, and it is not a finished replacement for it.

## Read this first

- **Early and rough.** Things will break, change and move around.
- **The UI is placeholder** for now.
- **WvW only.** It will likely not work for PvE raids, phases and the like. PvE support is not planned.
- **Close to ArcDPS where it counts.** In test fights your own damage, boons, cleanses, casts and weapon swaps match. Full squads are still being checked.
- **Condition damage is simulated.** The addon works out the ticks itself from the conditions on each target. It might show a small difference compared to ArcDPS, as I account for some things differently.
- **Logs hold only what WvW reports need**, for Elite Insights, LogCombiner and AxiBridge.

## New since 0.2.0

- **Updated for the game patches of 8 and 9 December.** Condition damage, weapon swaps, and facing and movement read correctly again.
- **The addon checks its own readings.** It tells you once on screen if something looks wrong, for example after a game update, and shows the result as Readings on the About page.
- **Should cope better with small game patches** by finding what it needs again on its own. A bigger patch can still need a new build.
- Hover a player row to see character and account name.
- A **Show mascots** switch that keeps the theme's borders, backgrounds and effects.

## Fixed

- Automatic update, Update now and Reinstall work again with the new Nexus version. If you have 0.2.2 or older, use Check for Updates in Nexus once.
- Some core Warriors showed as Ranger, and some core Mesmers as Guardian, in the meter and in fight logs.
- The meter no longer blinks blank while busy, and the shortest-fight setting now applies to history.
- Safer and lighter reading of game data.

## Fight logs

- Closer to ArcDPS on Fear, food procs, Soul Shards, pet condition damage and a few more traits and skills.

## Known gaps

- Full squads and large siege fights need more testing.
- No missile or breakbar events, and nothing for PvE phases or encounter analysis.

## Install

1. Install [Nexus](https://raidcore.gg/Nexus).
2. Download `scuffed_details.dll` below and put it in `Guild Wars 2\addons`.
3. Start the game, load the addon in the Nexus library, and open its settings from the quick access icon.

When the game starts it installs a newer build from `output.rethl.net` if there is one. You can turn that off under Settings, "System".

It reads the game directly, so a game update can stop it working until a new build is out. It can conflict with other addons, freeze or crash Guild Wars 2. Use it at your own risk.

## Feedback

Say what broke or which number looks wrong, on Discord (`retherichus`). For wrong numbers, attach the `.zevtc` of that fight.
