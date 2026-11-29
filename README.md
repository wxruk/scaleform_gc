# scaleform_gc

> [!CAUTION]
> Incomplete project, not ready for general use.

In-process Game Coordinator (GC) for Scaleform CS:GO (`1.35.3.4`), running locally without a separate GC server or full Steam API emulation.

## Features

- **Inventory:** Editing, equipping, case opening, stickers, patches, graffiti, StatTrak, storage units, name tags, music kits and the in-game store
- **Multiplayer:** Lobbies, dedicated servers and a functional server browser
- **Steam P2P networking for inventory data**
- **Live inventory editing via a WebSocket server**
- **Full Windows, Linux and macOS support**
- **Works without full Steam API emulation**

Missing inventory features (trade ups, souvenirs, StatTrak swaps, etc.) are planned. Operation-related features are not currently planned. Matchmaking is not planned, as a proper implementation would require a centralized server, which this project intentionally avoids.

## Installation

1. **Download base files (`1.35.3.4`)** via Steam console (`steam://open/console`):

   ```text
   download_depot 730 731 8557734092855680077
   download_depot 730 732 8776882849998287945
   ```
2. **Prepare the game folder:**
   - Locate the downloaded depots in `Steam/steamapps/content/app_730/`.
   - Merge `depot_731` and `depot_732` into a single folder.
   - Back up your original `csgo.exe`  .
3. **Install `scaleform_gc`:**
   - Download the latest archive from [Releases](../../releases).
   - Extract it into your merged folder, overwriting existing files.

> [!TIP]
> Launch the game directly. If you encounter a VAC warning, add `-steam` to your launch options.

## Building

- **Build:** Git, vcpkg, CMake 3.20+, C++20 ([workflow](.github/workflows/build.yml)).

## License

[2-Clause BSD](LICENSE)

## Credits
* **Mikko Kokko** - Author
* **Theeto** - Code reused from the predecessor project, unusual loot lists
* **.lime5568** - Scaleform adaptation
