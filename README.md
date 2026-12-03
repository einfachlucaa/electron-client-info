<p align="center"><img src="logo.png" width="120" alt="Electron Client app icon"></p>
<p align="center"><img src="logo-wordmark.svg" width="320" alt="ELECTRON"></p>

<h1 align="center">Electron Client</h1>
<p align="center"><b>Your Minecraft. Your Client.</b><br>A custom launcher for Minecraft: Java Edition by EinfachLucaa</p>

---

Electron Client is an independent launcher for **Minecraft: Java Edition**. It is currently used privately by the developer and a small group of friends; a public release may follow.

## Features
- **Microsoft account sign-in** in the system browser (OAuth 2.0 authorization code + PKCE). The launcher never sees passwords; tokens are stored encrypted on the device. No offline/cracked accounts.
- **Official game files only**: versions, libraries, assets and Java runtimes are downloaded from Mojang's servers and verified by hash.
- **Isolated profiles** with Vanilla, Fabric, Quilt, Forge and NeoForge; only compatible version/loader combinations are offered.
- **Modrinth integration**: mods, modpacks (.mrpack), resource packs and shaders with dependency resolution and SHA-512 verification.
- **Performance presets** based on well-known open-source optimisation mods (no FPS promises).
- **Server list** with live status (Server List Ping) and direct join.
- **Own design system** (ELECTRON DesignKit) with dark and light theme, a 3D player preview and a local cosmetics try-on (purely visual, no gameplay advantage, no shop).

## How sign-in works
1. The launcher opens the Microsoft sign-in page in the user's default browser.
2. Microsoft redirects back to a local loopback address (`http://localhost`) with an authorization code.
3. The launcher exchanges it for tokens, authenticates with Xbox Live / XSTS and the Minecraft services, checks game ownership and loads the player profile.
4. The Minecraft access token is only used to start the game the user owns. There is no backend server that receives user tokens.

## Screenshots
![Home](screenshots/home.png)
![Mod browser](screenshots/mods.png)
![Cosmetics try-on](screenshots/cosmetics.png)
![Server list](screenshots/servers.png)
![Light theme](screenshots/home-light.png)

## News
Announcements shown in the launcher are published in [`news.json`](news.json).

## Notice
Electron Client is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft. Minecraft is a trademark of Mojang AB. Mod data is provided by [Modrinth](https://modrinth.com).

Contact: via GitHub issues on this repository.
