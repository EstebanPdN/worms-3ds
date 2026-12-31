<h1 align="center">Worms 3DS</h1>

<p align="center">
  <a href="https://github.com/EstebanPdN/worms-3ds/releases"><img src="https://img.shields.io/github/v/release/EstebanPdN/worms-3ds?include_prereleases&amp;sort=date&amp;display_name=tag&amp;label=release&amp;color=207451" alt="Newest release including prereleases" height="22"></a>
  <a href="#requirements"><img src="https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Festebanpdn.github.io%2Fforge-store.html&amp;query=%28%2F%2F%2A%5B%40data-store-repo%3D%27EstebanPdN%2Fworms-3ds%27%5D%2F%2F%2A%5B%40class%3D%27store-chip+is-console%27%5D%29%5B1%5D&amp;label=platform&amp;color=466982" alt="3DS compatibility in the Forge catalog" height="22"></a>
  <a href="https://github.com/EstebanPdN/worms-3ds/releases"><img src="https://img.shields.io/github/downloads/EstebanPdN/worms-3ds/total?label=downloads&amp;color=29698A" alt="Downloads of all GitHub release assets, including checksums and QR codes" height="22"></a>
  <a href="https://github.com/EstebanPdN/worms-3ds/issues"><img src="https://img.shields.io/github/issues/EstebanPdN/worms-3ds?color=7559A2&amp;label=issues" alt="Open issues" height="22"></a>
  <a href="https://github.com/EstebanPdN/worms-3ds"><img src="https://img.shields.io/github/stars/EstebanPdN/worms-3ds?style=flat&amp;color=a56c19&amp;label=stars" alt="GitHub stars" height="22"></a>
</p>

<p align="center">
  <img src="docs/images/showcase-rounded.webp" alt="Worms 3DS with a match on the upper screen and the team HUD and radar on the lower screen" width="1200">
</p>

<p align="center">
  <strong>Take your squad into battle.</strong><br>
  Worms 3D, adapted for two screens on New Nintendo 3DS.
</p>

<p align="center">
  <a href="#download-and-installation">Download</a> ·
  <a href="#features">Features</a> ·
  <a href="https://estebanpdn.github.io/worms-3d.html">Project page</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="https://github.com/EstebanPdN/worms-3ds/releases">Changelog</a> ·
  <a href="#community-and-bug-reports">Community</a>
</p>

<p align="center">
  <a href="https://estebanpdn.github.io/"><img src="docs/images/website.svg" alt="Website" width="142" height="46"></a>
  <a href="https://estebanpdn.github.io/discord"><img src="docs/images/discord-official.svg" alt="Join Discord" width="166" height="46"></a>
  <a href="https://www.youtube.com/@EstebansForge"><img src="https://raw.githubusercontent.com/EstebanPdN/CitroGX/1954162cdf331aaa0b5793b4b95fcc43497b8c1d/docs/images/youtube.svg" alt="YouTube" width="142" height="46"></a>
  <a href="https://www.patreon.com/c/EstebanPdN"><img src="docs/images/patreon.svg" alt="Support on Patreon" width="216" height="46"></a>
</p>

I built this port for New Nintendo 3DS from the GameCube code I recovered in [my Worms 3D decompilation project](https://github.com/EstebanPdN/worms-3d-decomp).

This project was developed with the help of [OpenAI Codex](https://openai.com/codex/) and [Claude Code](https://claude.com/product/claude-code). Learn more about the development process [here](AI_DEVELOPMENT.md).

## Features

<table>
  <tr>
    <td width="50%" valign="top"><strong>Start a quick match</strong><br>Take your team into a 3D battlefield on the upper screen.</td>
    <td width="50%" valign="top"><strong>Keep the radar close</strong><br>Track up to four teams’ health beside the radar on the touch screen.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>Pick your weapon</strong><br>Open the lower-screen inventory to see what's available for the current turn.</td>
    <td width="50%" valign="top"><strong>Bring your own mods</strong><br>Load compatible local <code>.worms</code> packs from the SD card.</td>
  </tr>
</table>

## Download and installation

[Beta-02](https://github.com/EstebanPdN/worms-3ds/releases/tag/beta-02). The release includes the CIA, Homebrew Launcher build, FBI QR code and SHA-256 checksums.

### Requirements

- **New Nintendo 3DS, New Nintendo 3DS XL, or New Nintendo 2DS XL**.
- Your own European/PAL *Worms 3D* GameCube disc (`GWMP8P`, revision 0).
- Allow 1 GiB of free space on the SD card for `assets.worms`.

### Prepare the game data

1. Open [Forge 3DS Converter](https://github.com/EstebanPdN/forge-3ds-converter/releases/latest), select **Worms 3D**, and choose the ISO or RVZ from your own disc.
2. When the converter reports **Game data verified**, copy `assets.worms` to `sdmc:/3ds/worms3ds/assets.worms`.

### CIA / FBI

> [!CAUTION]
> [A player reported that the CIA conflicts with Crispy Strife](https://github.com/EstebanPdN/worms-3ds/issues/3). If you have Crispy Strife installed, use the 3DSX below. Cancel the installation if FBI asks to replace another game.

Install the CIA from your SD card with FBI, or use **Remote Install → Scan QR Code** with the QR on the [beta-02 release page](https://github.com/EstebanPdN/worms-3ds/releases/tag/beta-02).

<p align="center">
  <a href="https://github.com/EstebanPdN/worms-3ds/releases/tag/beta-02"><strong>beta-02</strong></a> · <a href="https://github.com/EstebanPdN/worms-3ds/releases">All releases</a>
</p>

<p align="center">
  <a href="https://github.com/EstebanPdN/worms-3ds/releases/download/beta-02/Worms-3D-beta-02.cia"><img src="docs/images/download-cia.svg" alt="Download CIA (beta-02)" width="210" height="46"></a>
  <a href="https://github.com/EstebanPdN/worms-3ds/releases/download/beta-02/Worms-3D-beta-02.3dsx"><img src="docs/images/download-3dsx.svg" alt="Homebrew 3DSX (beta-02)" width="210" height="46"></a>
</p>

### Homebrew Launcher / 3DSX

Put [`Worms-3D-beta-02.3dsx`](https://github.com/EstebanPdN/worms-3ds/releases/download/beta-02/Worms-3D-beta-02.3dsx) alongside `assets.worms` in `sdmc:/3ds/worms3ds/`. Open Worms 3DS in the Homebrew Launcher.

### Optional mods

Put compatible `.worms` mod packs in `sdmc:/3ds/worms3ds/mods/`.

## Screenshots

<p align="center">
  <img src="docs/images/weapons.webp" width="300" alt="A worm aiming a bazooka above the weapons inventory">
  <img src="docs/images/island.webp" width="300" alt="An overhead view of the island above the match radar and team HUD">
</p>

[View the startup logos, title screen, main menu and two-team HUD in beta-02](docs/images/beta-02-screens.png).

## Documentation

- [Installation guide](https://estebanpdn.github.io/worms-3d.html#install)
- [Beta-02 changelog](https://github.com/EstebanPdN/worms-3ds/releases/tag/beta-02)
- [AI development notes](AI_DEVELOPMENT.md)

## Community and bug reports

[Join the project Discord](https://estebanpdn.github.io/discord) for updates, testing and suggestions. [Open an issue](https://github.com/EstebanPdN/worms-3ds/issues) with your console model, launcher, build number, map, game mode and the steps to reproduce the issue. For conversion problems, include the disc ID and the converter's error message.

With **Developer → Debug buttons** enabled, press and release **SELECT** to save a diagnostic report under `sdmc:/3ds/worms3ds/dumps/`. Keep game files, saves and dumps out of public issues.

## Use of AI

Everyone has explicit permission to let AI tools and agents access, clone and index this repository. You may provide EstebanPdN’s original code and documentation in this repository to any AI system for context, training or fine-tuning. You may also use AI to adapt and reuse those contributions in new projects, including commercial ones, without asking for further permission. Follow the licenses that apply to the code you use and keep all required notices. This permission excludes game data, game images and other third-party materials.

## Credits

*Worms 3D* and its artwork belong to Team17 and their respective rights holders. Nintendo 3DS is a trademark of Nintendo. I distribute the port builds separately from the original game data. [New Nintendo 3DS wordmark reference](https://commons.wikimedia.org/wiki/File:New_Nintendo_3DS_logo.svg)
