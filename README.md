# BSMManager

Electron wrapper for BeatSaver that downloads maps and playlists directly into
your Beat Saber CustomLevels folder.

<img width="1360" height="835" alt="image" src="https://github.com/user-attachments/assets/01433ee4-7ea0-4e15-9201-78db64e99791" />
<img width="1384" height="868" alt="image" src="https://github.com/user-attachments/assets/2480548b-8ed4-4150-89cb-dc04c7d33ab7" />


## Features

- Prompts for the Beat Saber root folder on first launch and saves it to config
- Intercepts map downloads, extracts ZIPs, and deletes archives
- Auto-imports `.bplist` playlists and downloads maps by hash
- "Installed" panel that lists local maps and supports delete
- Progress indicator in the window and taskbar

## Requirements

- Windows
- Beat Saber installed
- Node.js (for development)

## Development

```bash
npm install
npm start
```

## Build

```bash
npm run build
```

`npm run pack` creates a directory build without an installer.
