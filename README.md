# DDS2 In-Game Wiki

[![CCgather: #9 worldwide, December 2026](https://img.shields.io/badge/CCgather-%239%20worldwide%20%C2%B7%20Dec%202026-7C4DEB?style=flat-square&labelColor=1a1038)](https://ccgather.com/leaderboard?u=mifsopo1)

The whole [drugdealersim.com](https://drugdealersim.com/wiki/dds2) wiki, on a panel inside Drug Dealer
Simulator 2. Press **F1**.

35 wiki pages mirrored from the site, the profit calculator, a recipe book, an item spawner, save
backups, a live-game diagnostics tab and a facts-and-myths reference — without alt-tabbing to a browser.

## Downloads

**[Get the latest release](../../releases/latest)** — or install it through
[DDS2 Mod Manager](https://github.com/631Brando/DDS2ModManager), which handles both halves for you.

This repository is the mod's **update channel**. DDS2 Mod Manager reads the update address from inside
the installed mod and checks here for newer releases; it shows you the version and these release notes
and asks before installing anything. Nothing here installs itself.

## Installing by hand

The download contains two folders, each named after where it goes, plus full install notes
(`INSTALL.txt`). **Both are required** — the pak is the panel, the mod folder is the content and tools.

| Folder in the zip | Goes to |
|---|---|
| `EddieWiki` | `<Steam>\...\DrugDealerSimulator2\Binaries\Win64\ue4ss\Mods\` |
| `EddieWiki_P` | `<Steam>\...\DrugDealerSimulator2\Content\Paks\LogicMods\` |

Needs [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases) — the **experimental** build, standard
flavour (not the `zDEV-` one).

If F1 does nothing, open `Binaries\Win64\ue4ss\UE4SS.log` and look for `DDS2 In-Game Wiki v1.0.0 READY`.
No line means UE4SS did not load the mod folder; the line without a panel means the pak is missing.

## Compatibility

Adds its own widget and its own data — it overwrites no vanilla asset and depends on no other mod.
Content from [Brando's Cartel Expansion](https://www.nexusmods.com/drugdealersimulator2) is recognised
if you have it and reads as reference if you don't.

Single-player is well tested; co-op has had less testing.

## Credits

Thanks to the DDS Modding Community. Wiki content from
[drugdealersim.com](https://drugdealersim.com/wiki/dds2).

**DDS Discord:** [discord.gg/dds](https://discord.gg/dds)

Enjoying it? [Support me on Ko-fi](https://ko-fi.com/mifsopo) — entirely optional, the mod is free and
always will be.
