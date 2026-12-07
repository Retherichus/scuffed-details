# Scuffed Details! 0.2.0 (experimental)

**Super work in progress.** A WvW damage meter, squad boon table and fight logger for Nexus. It does not need ArcDPS, and it is not a finished replacement for it.

## Read this first

- **Early and rough.** Things will break, change and move around.
- **The UI is placeholder** for now.
- **WvW only.** It will likely not work for PvE raids, phases and the like. PvE support is not planned.
- **Close to ArcDPS where it counts.** In test fights your own damage, boons, cleanses, casts and weapon swaps match. Full squads are still being checked.
- **Condition damage is simulated.** The addon works out the ticks itself from the conditions on each target. It might show a small difference compared to ArcDPS, as I account for some things differently.
- **Logs hold only what WvW reports need**, for Elite Insights, LogCombiner and AxiBridge.

## New

- **A redesigned breakdown window.** Four categories (Damage, Support, Takedowns & CC, Survival) with Overview, Skills, Targets and Combat Log. The number cards and columns change with the stat you are looking at.
- **Deaths and downs recap.** See what hit you, in order, from the last time you were at 90% health or more.
- **Down contribution per skill**, for one player or for everyone.
- **Layout profiles.** Save your windows, positions, looks and boon table, and switch in one click. Six WvW presets are included.
- **Mock fight** button in Settings, to set up your windows outside combat.
- **Anime FX:** each mascot has its own switches for pulsing with the beat, glowing when it cheers, hopping in and blinking.
- A **Move** button in the Settings header and on the Mascots tab.

## Changed

- Cleanses, strips and crowd control now have targets, skills, a timeline and a log in the breakdown.
- New installs end a fight log after 15 seconds without damage (was 10).

## Fight logs

Closer to what ArcDPS records:

- Siege fights: hits on siege weapons and gates, including from attackers the game does not name, are now written.
- Condition ticks from siege weapons are no longer too high, and trebuchet toxin ticks at its flat value.
- Buff information is included, so Elite Insights can work out boon stacks correctly.
- Weapon swaps of pets, spirits and clones, more effects, and the movement of agents from before they entered the fight.
- Fewer rows that should not be there, such as enemy pets and fights between players outside your squad.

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
