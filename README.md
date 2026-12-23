# <img src="src/main/resources/assets/autoreplants/icon.png" width="32" height="32" alt=""> AutoReplants

AutoReplants is a client-side **Fabric** mod for Minecraft **26.1, 26.1.1, 26.1.2, 26.2, 26.3, 26.4, and 26.4.1**. It automatically replants crops as you harvest them.

[Download on Modrinth](https://modrinth.com/mod/autoreplants) · [GitHub Releases](https://github.com/Mxlted/AutoReplants/releases) · [Report an issue](https://github.com/Mxlted/AutoReplants/issues) · [MIT License](LICENSE)

## How It Works

Hold a hoe in either hand and break a crop. AutoReplants uses matching seeds from your hotbar to replant it, then switches back to your original slot. By default, crops can be replanted at any growth stage.

No server installation is required. The planting spot must be within reach, and server rules can still prevent placement.

## Supported Crops

- Wheat, carrots, potatoes, beetroots, and nether wart
- Torchflowers, including fully grown flowers
- Pitcher crops, whether you break the upper or lower half

## Settings

Use [Mod Menu](https://modrinth.com/mod/modmenu) and [Cloth Config](https://modrinth.com/mod/cloth-config) for in-game settings, or edit `config/autoreplants.json` while Minecraft is closed. Saved settings still apply if you remove either mod.

| Setting | JSON key | Default |
| --- | --- | --- |
| Enabled | `enabled` | `true` |
| Require a hoe | `requireHoe` | `true` |
| Mature crops only | `matureOnly` | `false` |
| Replant delay | `replantDelay` | `2` ticks (0–10) |
| Sneak to bypass | `sneakBypass` | `false` |

With **Sneak to bypass** enabled, hold sneak to clear a field without replanting.

## Build from Source

Run the Gradle wrapper from the repository root with JDK 25.

- **Windows** `.\gradlew.bat build`
- **Linux and macOS** `sh gradlew build`

The installable mod is `build/libs/autoreplants-<version>.jar`.
