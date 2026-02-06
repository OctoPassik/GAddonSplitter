# GAddonSplitter — Garry's Mod Addon Splitter Tool

[![Python 3.7+](https://img.shields.io/badge/Python-3.7%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)]()

**GAddonSplitter** is a free, open-source desktop tool for splitting large Garry's Mod (GMod) addons into smaller parts. If your GMod addon exceeds the Steam Workshop upload size limit, this tool will split it into multiple parts while preserving the original folder structure.

## The Problem

Garry's Mod Steam Workshop has a **file size limit** for addon uploads. Large addons (maps, model packs, texture packs, content packs) often exceed this limit, making them impossible to upload as a single addon. Manually splitting addons is tedious, error-prone, and breaks the folder structure.

## The Solution

GAddonSplitter automatically splits your oversized GMod addon into multiple smaller parts, each within the size limit. Every part keeps the original folder hierarchy intact, so the addon works correctly when all parts are subscribed.

## Key Features

- **Split large GMod addons** into parts of any custom size (default: 300 MB)
- **Preserve folder structure** — each split part maintains the original directory layout
- **Modern GUI** — clean, intuitive interface built with CustomTkinter (dark/light mode)
- **Addon statistics** — view total size, file count, folder count, and file type breakdown before splitting
- **Real-time progress bar** — track the splitting process as it happens
- **Cross-platform** — works on Windows, Linux, and macOS
- **No data loss** — original addon files are never modified

## Screenshot

![GAddonSplitter Screenshot — Garry's Mod Addon Splitter GUI](https://images-ext-1.discordapp.net/external/yYexyWsm3duPKxQ08aBE5voSOFVHm0i9tJPev5Rvf8o/https/i.imgur.com/YVswRsd.png?format=webp&quality=lossless&width=736&height=662)

## Installation

### Option 1: Windows Executable (Recommended)

1. Download the latest `.exe` from the [Releases](https://github.com/OctoPassik/GAddonSplitter/releases) page.
2. Extract the ZIP file.
3. Run `GAddonSplitter.exe` — no Python required.

### Option 2: Run from Python

1. Install [Python 3.7+](https://www.python.org/downloads/).
2. Clone the repository:
   ```bash
   git clone https://github.com/OctoPassik/GAddonSplitter.git
   cd GAddonSplitter
   ```
3. Install dependencies:
   ```bash
   pip install customtkinter
   ```
4. Run the tool:
   ```bash
   python main.py
   ```

## How to Use

1. **Launch** GAddonSplitter.
2. **Select input** — click "Browse" and choose your addon folder (e.g., `addons/my_large_addon`).
3. **Select output** — choose where the split parts will be saved.
4. **Set max size** — enter the maximum size per part in MB (default: 300 MB).
5. **Click "Split Addon"** — the tool will split your addon and show progress.
6. **Upload parts** — upload each generated part (`addon_part_1`, `addon_part_2`, etc.) to Steam Workshop separately.

## Use Cases

- **Steam Workshop upload limit** — split addons that exceed the GMod Workshop file size cap
- **Large map packs** — break up collections of BSP maps into uploadable parts
- **Model/texture packs** — split large content packs (playermodels, props, materials)
- **Server content** — distribute server addon content across multiple Workshop items
- **Addon management** — organize oversized addons into manageable chunks

## FAQ

### What is the GMod Workshop size limit?
The Steam Workshop has a per-file upload limit. Addons exceeding this limit must be split into multiple parts.

### Will the split addon still work?
Yes. Each part preserves the original folder structure. Players subscribe to all parts and the content loads correctly in Garry's Mod.

### Does it modify my original addon?
No. GAddonSplitter only copies files to new folders — your original addon is never changed.

### What operating systems are supported?
Windows, Linux, and macOS. The Windows `.exe` version requires no additional setup.

## Keywords

`garrys mod addon splitter`, `gmod addon splitter`, `gmod split addon`, `gmod workshop size limit`, `garry's mod workshop upload limit`, `split large gmod addon`, `gmod addon too large`, `steam workshop file size limit gmod`, `gmod addon manager`, `gmod addon tool`

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## Contact

- **Discord**: .octopass
- **GitHub**: [OctoPassik/GAddonSplitter](https://github.com/OctoPassik/GAddonSplitter)

## Acknowledgements

- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) — modern UI framework for Python

## License

This project is open source and available under the [MIT License](LICENSE).
