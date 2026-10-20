# Installation

> ⚠️ **BETA: wild Pokémon battles only (for now).** Battles against trainers (NPCs) and other players still use Cobblemon's normal turn-based battles.

The mod goes in the `mods` folder of **both the game and the server**, together with the mods it needs.

## 1. Required

| Mod | Download |
|---|---|
| Minecraft **1.21.1** with **Fabric Loader** 0.18.4 or newer | [Fabric installer](https://fabricmc.net/use/installer/) (or create a Fabric 1.21.1 profile in your launcher) |
| **Fabric API** | [Modrinth](https://modrinth.com/mod/fabric-api) (pick a version for 1.21.1) |
| **Fabric Language Kotlin** | [Modrinth](https://modrinth.com/mod/fabric-language-kotlin) |
| **Cobblemon 1.7.3** (Fabric) | [Cobblemon 1.7.3 on Modrinth](https://modrinth.com/mod/cobblemon/version/kF7CvxTo) ⚠️ **not 1.8**: Cobblemon 1.8 is not supported yet |
| **Cobblemon Combat ZA** | [Modrinth](https://modrinth.com/mod/cobblemon-combat-za) or [GitHub Releases](https://github.com/VictorMotta/combat-za/releases) |

Java 21 is needed (current launchers already bring it).

## 2. Optional

| Mod | What it adds |
|---|---|
| [Cobblemon: Mega Showdown](https://modrinth.com/mod/cobblemon-mega-showdown) | Mega Evolution in battle (tested with 1.8.4+1.7.3+1.21.1) |
| [Xaero's Minimap](https://modrinth.com/mod/xaeros-minimap) | Party members on the map and shared party waypoints (tested with 26.4.2) |
| [Open Parties and Claims](https://modrinth.com/mod/open-parties-and-claims) | When it is on the server, its party is the one used (tested with 0.32.7) |

## 3. Not compatible

- **Cobblemon Fight or Flight Reborn**: both change how wild Pokémon fight; the game won't start with both. Remove it.

## Tips

- The easiest way: the **Modrinth App** installs the required mods by itself when you add Cobblemon Combat ZA to a Fabric 1.21.1
  profile.
- Made and tested with the **Cobbleverse** modpack (1.7.42), which already has everything above. Just add the mod (and remove Fight
  or Flight).
- Something wrong? [Open an issue](https://github.com/VictorMotta/combat-za/issues) with your `logs/latest.log`.

## Known issues

- Some chat messages are still only in Portuguese.
- Balance is still being tuned.
