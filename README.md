# AutoReplants

Automatically replants crops you break while holding a hoe, using matching seeds from your hotbar.

## How It Works

Hold a hoe in either hand and break a crop. AutoReplants uses matching seeds from your hotbar to replant the crop and restores your selected hotbar slot afterward.

By default, crops can be replanted at any growth stage.

## Supported Crops

- Wheat
- Carrots
- Potatoes
- Beetroots
- Nether wart
- Torchflowers, including fully grown flowers
- Pitcher crops, including breaking either half

## Settings

Install [Mod Menu](https://modrinth.com/mod/modmenu) and [Cloth Config](https://modrinth.com/mod/cloth-config) to access the settings screen. Both are optional.

| Setting | Default |
|---------|---------|
| Enabled | On |
| Require a hoe | On |
| Mature crops only | Off |
| Replant delay | 2 ticks (adjustable from 0–10) |
| Sneak to bypass | Off |

Enable **Sneak to bypass** to clear crops without replanting while sneaking.

Settings are saved in `config/autoreplants.json` and remain active even if Mod Menu or Cloth Config is removed.

## Compatibility

Client-side only. No server installation is required. Replanting respects normal interaction reach, and server rules can prevent placement.
