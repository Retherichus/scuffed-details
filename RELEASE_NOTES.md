# Scuffed Details! v0.1.0 — Experimental Preview

This is the first rough public preview of **Scuffed Details!**, a Guild Wars 2 combat-meter experiment for Nexus.

It currently includes damage done/taken views, skill and source breakdowns, native skill icons and names, pet-owner attribution, compact mouseover details, simulated remote condition damage, and an experimental all-player observation mode.

Remote condition damage is reconstructed from observed applications, durations, and available player attributes. These ticks are estimates rather than authoritative combat-log values and may differ from the game's final results. Some non-local NPC condition damage cannot currently be reconstructed accurately.

This build is shared as a by-product of reverse-engineering research. It is **not an ArcDPS replacement**, may be inaccurate, can break after game patches, and may still crash the game. Use it at your own risk and expect rough edges.

Installation: close Guild Wars 2 and place `scuffed_details.dll` in the game's `addons` directory.

This public release is binary-only and is not expected to receive regular maintenance or patch fixes. Experienced developers who genuinely want to continue the project or pursue a broader ArcDPS alternative may contact **Retherichus** to discuss private source access at the author's discretion.
