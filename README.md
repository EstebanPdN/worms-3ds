<h1 align="center">Worms 3DS</h1>

<p align="center">
  <a href="https://github.com/EstebanPdN/worms-3ds/releases"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Festebanpdn.github.io%2Fdata%2Fport-downloads.json&amp;query=%24.worms.versions%5B0%5D.tag&amp;label=release&amp;color=207451&amp;cacheSeconds=3600" alt="Latest release including prereleases" height="22"></a>
  <a href="#requirements"><img src="https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Festebanpdn.github.io%2Fforge-store.html&amp;query=%28%2F%2F%2A%5B%40data-store-repo%3D%27EstebanPdN%2Fworms-3ds%27%5D%2F%2F%2A%5B%40class%3D%27store-chip+is-console%27%5D%29%5B1%5D&amp;label=platform&amp;color=466982" alt="3DS compatibility in the Forge catalog" height="22"></a>
  <a href="https://github.com/EstebanPdN/worms-3ds/releases"><img src="https://img.shields.io/github/downloads/EstebanPdN/worms-3ds/total?label=downloads&amp;color=29698A" alt="Downloads of all GitHub release assets, including checksums and QR codes" height="22"></a>
  <a href="https://github.com/EstebanPdN/worms-3ds/issues"><img src="https://img.shields.io/github/issues/EstebanPdN/worms-3ds?label=issues&amp;color=7559A2" alt="Open issues" height="22"></a>
  <a href="https://github.com/EstebanPdN/worms-3ds"><img src="https://img.shields.io/github/stars/EstebanPdN/worms-3ds?style=flat&amp;color=a56c19&amp;label=stars" alt="GitHub stars" height="22"></a>
</p>

<p align="center">
  <img src="docs/images/showcase-rounded.webp" alt="Worms 3DS with a match on the upper screen and the team HUD and radar on the lower screen" width="1200">
</p>

<p align="center">
  <strong>A native port of <em>Worms 3D</em> for the New Nintendo 3DS family.</strong>
</p>

<p align="center">
  <a href="#download-and-installation">Download</a> ·
  <a href="#project-status">Status</a> ·
  <a href="#features">Features</a> ·
  <a href="#game-data">Game data</a> ·
  <a href="#building">Build guide</a> ·
  <a href="#credits">Credits</a> ·
  <a href="#community-and-bug-reports">Bug reports</a>
</p>

<p align="center">
  <a href="https://estebanpdn.github.io/"><img src="docs/images/website.svg" alt="Website" width="142" height="46"></a>
  <a href="https://estebanpdn.github.io/discord"><img src="docs/images/discord-official.svg" alt="Join Discord" width="166" height="46"></a>
  <a href="https://www.youtube.com/@EstebansForge"><img src="https://raw.githubusercontent.com/EstebanPdN/CitroGX/1954162cdf331aaa0b5793b4b95fcc43497b8c1d/docs/images/youtube.svg" alt="YouTube" width="142" height="46"></a>
  <a href="https://www.patreon.com/c/EstebanPdN"><img src="docs/images/patreon.svg" alt="Support on Patreon" width="216" height="46"></a>
</p>

<p align="center">This project was developed with the help of <a href="https://openai.com/codex/">OpenAI Codex</a> and <a href="https://claude.com/product/claude-code">Claude Code</a>.</p>

## Project status

**Public beta for New 3DS, New 3DS XL and New 2DS XL.** You need the European GameCube disc. Check the [CIA warning](#cia--fbi) before installing.

## Features

Start a quick match on the upper screen. The touch screen shows the radar and health bars for up to four teams.

<p align="center">
  <img src="https://raw.githubusercontent.com/EstebanPdN/estebanpdn.github.io/8a0bf8b0bfa7a591c1e2abbf6f262931583fd488/public/assets/captures/worms-3d/tower.webp" alt="A Worms 3DS match on the tower map" width="720">
</p>

Open the inventory to pick a weapon and check the remaining turn time. You can load local `.worms` packs from the SD card.

<a id="screenshots"></a>

<p align="center">
  <img src="docs/images/weapons.webp" width="300" alt="A worm aiming a bazooka above the weapons inventory">
  <img src="docs/images/island.webp" width="300" alt="An overhead view of the island above the match radar and team HUD">
</p>

[View the startup logos, title screen, main menu and two-team HUD in beta-02](docs/images/beta-02-screens.png).

<a id="installation"></a>
<a id="releases"></a>

## Download and installation

<a id="requirements"></a>

- **New Nintendo 3DS, New Nintendo 3DS XL, or New Nintendo 2DS XL**.
- Your own European/PAL *Worms 3D* GameCube disc (`GWMP8P`, revision 0).
- Allow 1 GiB of free space on the SD card for `assets.worms`.

<a id="cia--fbi"></a>

> [!CAUTION]
> [A player reported that the CIA conflicts with Crispy Strife](https://github.com/EstebanPdN/worms-3ds/issues/3). If you have Crispy Strife installed, use the 3DSX below. Cancel the installation if FBI asks to replace another game.

<p align="center">
  <a href="https://github.com/EstebanPdN/worms-3ds/releases/tag/beta-02"><strong>beta-02</strong></a> · <a href="https://github.com/EstebanPdN/worms-3ds/releases">All releases</a>
</p>

<p align="center">
  <a href="https://github.com/EstebanPdN/worms-3ds/releases/download/beta-02/Worms-3D-beta-02.cia"><img src="docs/images/download-cia.svg" alt="Download CIA (beta-02)" width="210" height="46"></a>
  <a href="https://github.com/EstebanPdN/worms-3ds/releases/download/beta-02/Worms-3D-beta-02.3dsx"><img src="docs/images/download-3dsx.svg" alt="Homebrew 3DSX (beta-02)" width="210" height="46"></a>
</p>

<a id="game-data"></a>

1. Open [Forge 3DS Converter](https://github.com/EstebanPdN/forge-3ds-converter/releases/latest), select **Worms 3D**, and choose the ISO or RVZ from your own disc.
2. When the converter reports **Game data verified**, copy `assets.worms` to `sdmc:/3ds/worms3ds/assets.worms`.

Install the CIA from your SD card with FBI, or use **Remote Install → Scan QR Code** with the QR on the [beta-02 release page](https://github.com/EstebanPdN/worms-3ds/releases/tag/beta-02).

For Homebrew Launcher, put [`Worms-3D-beta-02.3dsx`](https://github.com/EstebanPdN/worms-3ds/releases/download/beta-02/Worms-3D-beta-02.3dsx) alongside `assets.worms` in `sdmc:/3ds/worms3ds/`. Launch Worms 3DS from there.

Put compatible `.worms` mod packs in `sdmc:/3ds/worms3ds/mods/`.

[Project page](https://estebanpdn.github.io/worms-3d.html) · [Installation guide](https://estebanpdn.github.io/worms-3d.html#install) · [Beta-02 changelog](https://github.com/EstebanPdN/worms-3ds/releases/tag/beta-02)

## Powered by CitroGX

The 3DS development build uses [CitroGX](https://github.com/EstebanPdN/CitroGX) for 3D models and materials, including the wardrobe preview. These changes are separate from beta-02. [Rendering notes](https://github.com/EstebanPdN/CitroGX/pull/9)

## Building

This repository contains the beta downloads and guides. The [decompilation project](https://github.com/EstebanPdN/worms-3d-decomp) contains the recovered GameCube code and [Mac build instructions](https://github.com/EstebanPdN/worms-3d-decomp#building). It does not build the 3DS beta.

[How I developed this project](AI_DEVELOPMENT.md)

## License

*Worms 3D* and its artwork belong to Team17 and their respective rights holders. Nintendo 3DS is a trademark of Nintendo. The downloads exclude the original game data.

## Credits

- Team17 — the original *Worms 3D*.
- EstebanPdN — [GameCube code recovery](https://github.com/EstebanPdN/worms-3d-decomp) and the 3DS port.
- [New Nintendo 3DS wordmark reference](https://commons.wikimedia.org/wiki/File:New_Nintendo_3DS_logo.svg)

<a id="bug-reports"></a>

## Community and bug reports

[Join the project Discord](https://estebanpdn.github.io/discord) for updates, testing and suggestions. [Open an issue](https://github.com/EstebanPdN/worms-3ds/issues) with your console model, launcher, build number, map, game mode and the steps to reproduce the issue. For conversion problems, include the disc ID and the converter's error message.

With **Developer → Debug buttons** enabled, press and release **SELECT** to save a diagnostic report under `sdmc:/3ds/worms3ds/dumps/`. Keep game files, saves and dumps out of public issues.
