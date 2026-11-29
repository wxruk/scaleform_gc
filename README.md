# scaleform_gc

> [!CAUTION]
> This project is incomplete and not ready for general use.

In Valve games, the Game Coordinator (GC) is a backend service most notably responsible for matchmaking and inventory management (like loadouts and skins). This project redirects the GC traffic to a custom, in-process implementation, eliminating the need for a separate GC server.

## Features

- **Inventory:** Editing, equipping, case opening, stickers, patches, graffiti, StatTrak, storage units, name tags, music kits and the in-game store
- **Multiplayer:** Lobbies, dedicated servers and a functional server browser
- Steam P2P networking for inventory data
- Live inventory editing via a WebSocket server
- [Multi-version support](docs/versions.md) (experimental)
- Full Windows, Linux and macOS support
- Works without full Steam API emulation

Missing inventory features (trade ups, souvenirs, StatTrak swaps, etc.) are planned. Operation-related features are not currently planned. Matchmaking is not planned, as a proper implementation would require a centralized server, which this project intentionally avoids.

## Installation

1. Get the 1.35.1.6 game files

The current version of CS:GO on Steam is not the build this fork targets, so the old files have to be downloaded from the Steam console. Open it with steam://open/console (or the Steam menu, then Console) and run:

- download_depot 730 731 899345656560393047
- download_depot 730 732 899345656560393047

<!-- TODO: double check that depot 732 really uses the same manifest id as depot 731 and fix the link above -->

Steam prints the download location when each command finishes. By default the files end up in steamapps/content/app_730/depot_731 and steamapps/content/app_730/depot_732. Copy the contents of both folders into one game directory.

2. Install scaleform_gc

Download the latest release from the releases page, or build it yourself (see Building)
Navigate to the game directory you assembled in step 1
Back up your existing launcher executables as they'll be overwritten (i.e. csgo.exe, srcds.exe)
Extract the contents of the archive to the game directory, replace the executables when prompted
Launch the game. If you get the annoying VAC message box, launch the game with the -steam argument

## Inventory editing

### Realtime editing

The GC exposes a local WebSocket API for inventory editors. An editor can read the inventory and send changes while the game is running. Changes appear in-game immediately and are saved to inventory.txt. In-game inventory changes are also sent to the connected editor.

A web-based realtime editor is available [here](https://github.com/mikkokko/csgo_invedit). The default `inventory_editor_origin` in `csgo_gc/config.txt` allows connections from its site. To use another editor, set it to the `Origin` that editor provides.

### Offline editing

See [available GUI editors](https://github.com/mikkokko/csgo_gc/issues/82). There is also a guide for editing inventory.txt by hand [here](https://gist.github.com/dricotec/1ae3deb06c42012970c00df914348e76) if you want to do that for some reason.

## Configuration

See [csgo_gc/config.txt](examples/config.txt) for available options.

## Bug reports and support

Report bugs by opening an issue and following the instructions. If the issue doesn't appear to be strictly GC related, verify that it doesn't happen on a clean game (no csgo_gc installed).

For support, ideas, and general discussion, use [Discussions](https://github.com/mikkokko/csgo_gc/discussions).

## Building

Requires Git, vcpkg, CMake 3.20+, and a compiler with C++20 support. See [the continuous build workflow](.github/workflows/build.yml) for details.

## License

[2-Clause BSD](LICENSE)

## Credits
* **Mikko Kokko** - Author
* **Theeto** - Code reused from the predecessor project, unusual loot lists
