# BSMManager

[GitHub Release](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffilispeen%2FBSMManager%2Freleases)
[Build and Release](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffilispeen%2FBSMManager%2Factions%2Fworkflows%2Frelease.yml)
[License: ISC](https://www.google.com/search?q=LICENSE)

Desktop wrapper for [BeatSaver](https://www.google.com/search?q=https%3A%2F%2Fbeatsaver.com) built with Electron. It downloads custom maps and `.bplist` playlists directly into your Beat Saber `CustomLevels` folder, extracts archives automatically, and adds a local map manager inside the BeatSaver interface.





## Features

- Intercepts BeatSaver `.zip` map downloads, extracts them into `Beat Saber_Data/CustomLevels`, saves each map hash to `hash.txt`, and deletes the archive afterward.
- Imports `.bplist` playlists by parsing song hashes, fetching up to 5 maps at once from the BeatSaver CDN, and extracting them into named folders.
- Adds an **Installed** tab to the BeatSaver navigation bar with cover art, difficulty badges, BPM, audio previews, sorting (A-Z, duration, install date), and map deletion.
- Tracks active downloads with a progress bar at the bottom of the window and on the Windows taskbar icon.
- Removes One-Click and Login links from the embedded BeatSaver pages.
- Prompts for your Beat Saber root folder on first launch and saves the path locally.

## Installation

Download the latest Windows build from the [Releases](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffilispeen%2FBSMManager%2Freleases) page:

| Package | File pattern | Description |
| :--- | :--- | :--- |
| Installer | `BSMManager.Setup.<version>.exe` | Standard NSIS installer for Windows |
| Portable | `BSMManager.<version>.exe` | Single executable, no installation required |
| Archive | `BSMManager-<version>-win.zip` | Unpacked portable build |

> [!NOTE]
> BSMManager targets Windows and requires an existing Beat Saber installation.

## Usage

1. Launch BSMManager. On the first run, pick the Beat Saber root folder (the directory containing `Beat Saber.exe`).
2. Browse BeatSaver as usual and download maps or `.bplist` playlists. Files extract straight into `Beat Saber_Data/CustomLevels`.
3. Open **Installed** in the top navigation bar to browse local maps, listen to song previews, sort your library, or delete maps you no longer want.

To change or inspect the configured game directory later, use **File > Set Beat Saber Folder...** or **File > Open Beat Saber Folder** in the menu bar.

> [!TIP]
> Press `Esc` to close the Installed Maps overlay without leaving the current BeatSaver page.

## Development

Requires [Node.js](https://www.google.com/search?q=https%3A%2F%2Fnodejs.org%2F) (CI builds on Node 25).

```bash
git clone https://github.com/filispeen/BSMManager.git
cd BSMManager
npm install
npm start
```

### Build packages

```bash
npm run build
```

This runs `electron-builder` and writes the NSIS installer, portable executable, and ZIP archive to `dist/`.

To produce an unpacked directory build without an installer:

```bash
npm run pack
```

### Configuration

Download limits and endpoints live in `config.js`:

| Constant | Default | Purpose |
| :--- | :--- | :--- |
| `BEATSAVER_URL` | `https://beatsaver.com` | Base site loaded in the Electron window |
| `PLAYLIST_CDN_PREFIX` | `https://r2cdn.beatsaver.com` | CDN prefix for playlist map downloads |
| `PARALLEL_DOWNLOADS` | `5` | Maximum concurrent map downloads during playlist import |
| `DOWNLOAD_TIMEOUT_MS` | `30000` | Per-file download timeout in milliseconds |
