# GTA VI UGC Multiplayer

The public distribution hub for **gta6-ugc-mp**, an independent multiplayer framework for Grand Theft Auto VI. It enables players to join community-hosted servers and server owners to build custom multiplayer experiences using Lua resources, including gameplay, commands and in-game interfaces.

This repository hosts Windows downloads, release notes, launcher update feeds, the in-game UI runtime and the public mod catalogue. The framework's source code is maintained separately. The project is in active development.

**[Read the guide](https://meta-hub.github.io/ugc-docs/)** to join a server, run your own or write Lua resources for one.

## Downloads

Choose **Stable** for tested releases or **Beta** to try the latest changes and help test the framework.

| Package | Stable | Beta |
| --- | --- | --- |
| **Player launcher** | [Download EXE](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/latest/download/ugc-launcher-setup.exe) | [Download EXE](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/download/launcher-beta-feed/ugc-launcher-setup.exe) |
| **Server launcher** | [Download EXE](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/download/server-launcher-feed/ugc-server-launcher-setup.exe) | [Download EXE](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/download/server-beta-feed/ugc-server-launcher-setup.exe) |
| **Portable dedicated server** | [Download ZIP](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/download/server-launcher-feed/ugc-server-portable.zip) | [Download ZIP](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/download/server-beta-feed/ugc-server-portable.zip) |

[Browse all releases and changelogs](https://github.com/meta-hub/gta6-ugc-mp-releases/releases)

## Play multiplayer

The player launcher manages the in-game client, saved and recent servers, direct connections, game and emulator settings, and updates.

1. Install the player launcher. Windows SmartScreen may warn because the installer does not yet have a Windows code-signing certificate.
2. On first launch, let it download the required in-game UI runtime (approximately 190 MB).
3. In Settings, select your own game installation and a supported emulator. VODKA is the default, with experimental support for Larp More Better.
4. Choose **Connect to IP** and enter the address provided by your server host.

You need your own copy of the game and a compatible emulator installation. Game files are not distributed here.

## Host a server

The server launcher includes the dedicated server and provides a graphical control panel for managing the server, players, resources, settings, logs and console commands. A fresh installation can create a server with its default configuration and bundled core Lua resources.

For portable installations or console-based hosting, extract the portable ZIP to a folder and open the included server launcher or run `ugc-server.exe` directly. The package includes the server, launcher, configuration and core resources. Portable installations are updated manually.

Players download the resources they need when connecting to a server. Keep your player and server builds on compatible network protocol versions, especially when testing Beta releases.

## Release channels and updates

- **Stable** receives builds promoted after Beta testing.
- **Beta** receives newer development builds and may contain bugs or breaking changes.
- The player launcher checks for signed updates on startup and before joining a server when automatic updates are enabled.
- Installed server launchers offer updates to the bundled server and control panel. Owners choose when to install them.
- Both launchers allow you to change channels in Settings. Beta checks both feeds and selects the newest eligible version. Switching back to Stable takes effect when a newer Stable version becomes available.

## Mods and resources

Server owners can browse the mod catalogue from the server launcher's **Mods** page, install resources from public GitHub repositories and manage their updates.

To write your own, start with [Your first resource](https://meta-hub.github.io/ugc-docs/guide/getting-started). The guide also covers [add-on cars](https://meta-hub.github.io/ugc-docs/guide/add-on-cars) and [add-on weapons](https://meta-hub.github.io/ugc-docs/guide/add-on-weapons), and has the full API reference.

Resource developers can publish their Lua resources on GitHub and [submit a mod listing request](https://github.com/meta-hub/gta6-ugc-mp-releases/issues/new?title=Mod%20listing%20request) for inclusion in the curated catalogue. Include the repository URL and a description of the resource.

## Release assets

| Release or feed | Purpose |
| --- | --- |
| [Player Stable](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/latest) · `v<version>` | Versioned Stable player installers and signed update manifests. |
| [Player Beta](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/tag/launcher-beta-feed) · `v<version>-beta` | Versioned Beta player installers and the current Beta update feed. |
| [Server Stable](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/tag/server-launcher-feed) · `server-v<version>` | Stable server installers, portable packages and update manifests. |
| [Server Beta](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/tag/server-beta-feed) · `server-v<version>-beta` | Beta server installers, portable packages and update manifests. |
| `ui-runtime-*` | Chromium-based in-game UI runtime, downloaded and verified automatically by the player launcher. |
| [`mod-catalogue`](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/tag/mod-catalogue) | The mod catalogue JSON used by the server launcher to discover listed community resources. |

GitHub's **Latest** release points to the Stable player launcher. Use the download table above for server packages and Beta builds.

## Third-party components

The distributed packages include [ViceHook](https://github.com/0x000NULL/vicehook) (MIT), [CEF](https://github.com/chromiumembedded/cef) and [CefSharp](https://github.com/cefsharp/CefSharp) (BSD-3-Clause), and .NET (MIT). See the bundled licences for details.
