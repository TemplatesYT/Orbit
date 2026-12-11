<p align="center">
  <img src=".github/readme/orbit-logo.svg" width="480" alt="Orbit">
</p>
 
<p align="center">
  <img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-7c3aed?style=for-the-badge">
  <img alt="Windows 10 / 11 x64" src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-2f80ed?style=for-the-badge">
  <img alt="C++20" src="https://img.shields.io/badge/C%2B%2B-20-22d3ee?style=for-the-badge">
  <img alt="Direct3D 11" src="https://img.shields.io/badge/Direct3D-11-22d3ee?style=for-the-badge">
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET-10-22d3ee?style=for-the-badge">
</p>
 
<p align="center">
  <b><a href="#about">About</a></b> ·
  <b><a href="#whats-different-from-rocketswap">What's different</a></b> ·
  <b><a href="#features">Features</a></b> ·
  <b><a href="#planned">Planned</a></b> ·
  <b><a href="#building-from-source">Building</a></b> ·
  <b><a href="#project-layout">Layout</a></b> ·
  <b><a href="#credits-and-license">Credits &amp; license</a></b>
</p>
 
## About
 
**Orbit** is a free Windows app for customizing Rocket League on your own PC. Swap or spawn items, recolor arenas and cars, load workshop maps, add in-game overlays and more, all from one native app written in C++ with a Direct3D 11 interface.
 
Orbit is a fork of **[RocketSwap](https://github.com/RocketSwapDev/RocketSwap)** by nata &amp; Storm, released under the same GPL v3 license. It's a small project shared with friends.
 
> [!IMPORTANT]
> Orbit is a fan-made project. It is **not affiliated with, endorsed by or supported by Psyonix or Epic Games**. Rocket League and its items are trademarks of their owners. Orbit changes game files and memory on your own computer: use it at your own risk, and only with a copy of the game you own.
 
## What's different from RocketSwap
 
This section lists the changes Orbit makes to the original, as the GPL asks.
 
- Renamed and rebranded to **Orbit**, with a new logo.
- Own update-signing key (the original's key is not used).
- UI rework and new features: see [Planned](#planned). Anything listed there is **not finished yet**.
 
Everything else works the way it does in RocketSwap.
 
## Features
 
<sub>✅ **Working** &nbsp;·&nbsp; 🧪 **In testing** &nbsp;·&nbsp; 🔬 **Experimental**</sub>
 
These come from RocketSwap and may change as Orbit grows.
 
**🎨 Items &amp; inventory**
- ✅ Titles: catalog and custom colored titles
- ✅ Local item spawning, including painted items
- ✅ Item swaps: wheels, decals, boosts, cars and more
- ✅ Player anthem swaps, custom paints and alpha boost colors
- ✅ Preset codes (BakkesMod compatible)
 
**🎮 Gameplay tools**
- ✅ Workshop maps: browse, download and load
- ✅ In-game workshop menu
- ✅ Instant Suite (post-match actions) and custom quick chats
- ✅ Custom sounds: goal, crossbar and flip reset MP3s
- 🔬 Match Map: play matches on your chosen arena
 
**🚗 Car &amp; lobby customization**
- ✅ Car and team colors, custom lobby, profile pictures, extended camera
- ✅ Wheel camber, wheel trim and headlights
- 🔬 Live lobby changes, advanced camber, every map in custom lobby
- 🔬 Custom boost, car trim and reset indicator colors
 
**🏆 Ranks &amp; identity**
- ✅ Custom rank, ping, display name and friends list (local only)
 
**📊 Overlays &amp; stats**
- ✅ Rank and MMR overlay, ball speed, FPS and frame-time, controller and keyboard input
- ✅ Session tracker and match history
 
**🖼️ Custom textures**
- ✅ Custom decals, balls, boost meters and cars
- 🧪 Decal Studio: 3D decal painter and ZIP exporter
 
**⚙️ App**
- ✅ Epic Games, Steam and Heroic
- ✅ Repair tool and error reports
- 🧪 RLBot: play offline against community AI bots (powered by [RLBot](https://rlbot.org))
 
## Planned
 
Not built yet. This list will be updated as things land.
 
- [ ] **UI rework:** sidebar feature search, collapsible sidebar groups, a bigger Launch / Stop button with the platform shown, and a top bar with a theme toggle, language and settings.
- [ ] **Offline launch switch:** a toggle next to Launch that starts the game the same way Epic's own "launch without anti-cheat" option does. Online play is unavailable in this mode, by design. Epic only.
 
## Building from source
 
Orbit builds on **Windows 10 / 11 x64** only.
 
| Tool | Version | Used for |
|---|---|---|
| Visual Studio | 2026 (18) or 2022, with **Desktop development with C++** | The app, CMake and Ninja |
| .NET SDK | 10.0 | The C# helper programs in `tools/` |
| Python | 3.13 | The Python helpers (built with PyInstaller) |
| Java | any recent JRE | Compiling the in-game ActionScript menus |
 
1. **Get the helper programs.** The prebuilt helpers (about 1.3 GB) aren't stored in git. This script copies them into `assets/tools`:
 
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File tools\get-helpers.ps1
   ```
 
2. **Build the app** from a *Developer PowerShell for VS*:
 
   ```powershell
   cmake --preset release
   cmake --build --preset release --target RocketSwap
   ```
 
   The app is written to `build\release\bin\`, with its assets next to it. (The CMake target and exe still use the RocketSwap name until the rename is finished.)
 
3. **Run the tests** that cover your change. Each one is its own CMake target, for example:
 
   ```powershell
   cmake --build --preset release --target RocketSwapUpdateSignatureContracts
   build\release\bin\RocketSwapUpdateSignatureContracts.exe "$env:TEMP\orbit-signature-test"
   ```
 
A full release build rebuilds every helper, runs all the contract tests and makes the portable package. See `HOW_TO_REBUILD.md` and `RELEASE.md` for the full steps, including update signing with your own key.
 
## Project layout
 
| Path | What's there |
|---|---|
| `src/app` | App startup, window, settings, updates and Discord presence |
| `src/ui` | The interface: pages, components, navigation and theme |
| `src/backend` | Everything that talks to the game: items, presets, overlays, tracker and workshop |
| `src/update` | Update package signature checks |
| `tools/` | Helper programs (C#, Python, ActionScript), build scripts and tests |
| `installer/` | The installer |
| `assets/` | Catalogs, icons, fonts and images the app ships with |
| `third_party/` | Dear ImGui, nlohmann/json and miniz |
 
## Credits and license
 
Orbit is based on **[RocketSwap](https://github.com/RocketSwapDev/RocketSwap)** by nata &amp; Storm and its contributors. Thank you for making it open source.
 
Orbit is licensed under the **GNU General Public License v3.0**: see [LICENSE](LICENSE). The original copyright notices are kept in the source files. Third-party code keeps its own license: Dear ImGui, nlohmann/json and miniz in `third_party/` (all MIT), and the notices in `assets/licenses/`. Offline bot matches are powered by **[RLBot](https://rlbot.org)** (MIT License, see `assets/licenses/RLBot.LICENSE.txt`).
 
The Orbit logo is original artwork. Orbit is not affiliated with Psyonix or Epic Games.
 
