# BactroMod for Horizon

Small visual fixes: lower fire and shield, no pumpkin blur, item size, brightness and fog switches.

This is an unofficial port of the Fabric mod **[BactroMod](https://modrinth.com/mod/bactromod)** by **Bactrosaurus** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-bactromod/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/bactromod> |
| Source code | <https://github.com/Bactrosaurus/bactromod> |

![The settings screen](screenshots/config.jpg)

> **Multiplayer:** More brightness and less fog can be against a server's rules. Check them first. Both are off until you turn them on.

## What it does

- **Lower fire and shield** so they block less of your view.
- **No pumpkin overlay.**
- **Brightness boost and fog switches** for lava, water, powder snow, blindness, darkness and distance. These start off.
- **See the map in a boat**, and a fix for the shield while using a riptide trident.
- **Item scaling** sets how big each held item looks.
- **F3+F4 without permission** opens the switcher; the server still decides.

## How to use it

Open **Options > Mods > BactroMod > Config**.

## Good to know

- The original starts with brightness at 15 and all fog off. This port starts with the normal brightness and fog, because some servers don't allow that.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `bactromod-4.2.0.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-bactromod/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-bactromod`

## Credits and licence

- **BactroMod** by Bactrosaurus, LGPL-3.0-or-later. 
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **LGPL-3.0-or-later**, the original's licence: [LICENSE](LICENSE). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
