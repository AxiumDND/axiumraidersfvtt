# Axium's Raiders of the Serpent Sea

Enhanced content module for Raiders of the Serpent Seas, providing maps, tokens, and Theatre of the Mind scenes.

## Status

- **Current version:** 14.0.2
- **Supported Foundry VTT:** v11 through v14 (`compatibility` in `module.json`: minimum 11, verified 14, maximum 14)

Verified on Foundry VTT v14. Also compatible with v12 and v13. Basic compatibility with v11 (some features may have limited functionality).

## Features

- Enhanced maps tested through Foundry VTT v14
- Theatre of the Mind scenes
- Custom token art
- Integrated tile-based interactions
- Scene automation using Monk's Active Tiles

## Requirements

### Core Software
- Foundry VTT v11 through v14 (v13 or v14 recommended)
- DnD5e System

### Recommended Modules

These four modules are recommendations (`relationships.recommends` in `module.json`), not install requirements. A 28 April 2026 change stopped Foundry from blocking this module when they are missing. Install them when you want the behaviour each one enables:

- Monk's Active Tile Triggers (`monks-active-tiles`) — interactive tile automations used throughout the adventure scenes
- Tagger (`tagger`) — tag-based tile triggers used by Monk's Active Tiles
- JB2A (`JB2A_DnD5e`, Jules&Ben's Animated Assets) — visual effects referenced by scenes and macros
- Tile Scroll (`tile-scroll`) — scrolling Theatre of the Mind tile backgrounds

## Project structure

Content module. Compendium data lives in LevelDB packs; art sits beside the manifest.

```
module.json          Manifest: version, Foundry compatibility, recommendations, packs
packs/               Compendiums (actors, cards, items, journals, macros, maps, playlists, rolltables, adventure)
maps/                Scene maps, grouped by chapter
tiles/               Tile art, grouped by chapter
tokens/              Token art (monsters, NPCs, random NPCs)
assets/              Banners and scene thumbnails
scripts/             Local scripts that audit and repair pack data and thumbnails
```

## Installation

1. In Foundry VTT's module installer, use this manifest URL:
   ```
   https://raw.githubusercontent.com/AxiumDND/axiumraidersfvtt/main/module.json
   ```
   This will always install the latest version of the module.

2. Click "Install" and wait for the installation to complete
3. Enable the module in your world's module settings
4. Optionally install and enable the recommended modules above (Monk's Active Tile Triggers, Tagger, JB2A, and Tile Scroll) for tile automation, tags, animated effects, and scrolling Theatre of the Mind backgrounds

### Troubleshooting installation

[Issue #1, "Module not installing"](https://github.com/AxiumDND/axiumraidersfvtt/issues/1), is still open. In that report, pasting the manifest URL made Foundry show a download, but the module never appeared under installed modules. The reporter was on Foundry VTT v12 stable (build 331) and then received this package warning:

```
Metadata validation failed for module "axiumraidersfvtt": The file "styles/module.css" included by module axiumraidersfvtt does not exist
```

That report is not resolved here. If installation stops the same way, comment on issue #1 with your Foundry version and build and the full warning text.

Other checks if install still fails:

1. Confirm the manifest URL matches the one in the steps above
2. Confirm your Foundry version is inside the supported range (v11 through v14)
3. Clear your browser cache and try the install again
4. For a different problem, report it on the [GitHub issue tracker](https://github.com/AxiumDND/axiumraidersfvtt/issues)

## Content

This module includes:
- Pre-configured scenes and maps
- Custom tokens and artwork
- Journal entries
- Playlists for ambiance
- Macros for scene automation
- Roll tables for random encounters

## Version Compatibility

- Verified on Foundry VTT v14 (latest supported)
- Fully compatible with v12 and v13
- Basic compatibility with v11 (some features may have limited functionality)

## Support

For issues or feature requests, please use the [GitHub Issue Tracker](https://github.com/AxiumDND/axiumraidersfvtt/issues)

## License

This module is licensed under the MIT License. See LICENSE file for details.

## Credits

Created by Axium
Based on "Raiders of the Serpent Sea" by Ghostfire Gaming
