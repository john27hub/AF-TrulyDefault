<div align="center">

# AZIFY: TRULY DEFAULT

**Vanilla, as you remember it. Only better.**

<img src="azifyss/ss1.jpg" alt="AziFy Truly Default" width="100%">

![Version](https://img.shields.io/badge/version-3.0-f16436?style=flat-square)
![Supported](https://img.shields.io/badge/Minecraft_Bedrock-up_to_26.50-3c8527?style=flat-square)
![Next](https://img.shields.io/badge/26.60-in_development-2f6fb0?style=flat-square)
![Type](https://img.shields.io/badge/type-shader-555555?style=flat-square)
![Status](https://img.shields.io/badge/status-experimental-c9922e?style=flat-square)

<a href="https://github.com/Aziangelo/AF-TrulyDefault/releases"><img src="https://img.shields.io/badge/DOWNLOAD-3c8527?style=for-the-badge" alt="Download" height="36"></a>
<a href="#installation"><img src="https://img.shields.io/badge/INSTALL_GUIDE-2b2b2b?style=for-the-badge" alt="Install guide" height="36"></a>
<a href="#customization"><img src="https://img.shields.io/badge/CUSTOMIZE-2b2b2b?style=for-the-badge" alt="Customize" height="36"></a>

</div>

---

AziFy Truly Default enhances the classic vanilla look of Minecraft. It aims to stay lightweight while delivering realistic visuals, without losing the style of the original game.

> [!IMPORTANT]
> **Works on Minecraft Bedrock up to version 26.50.** Support for **26.60** is in development and coming soon. If you rely on this shader, hold off on updating your game until it is released.

> [!WARNING]
> This is an experimental project. Expect bugs and changes.

<table>
  <tr>
    <td align="center" width="33%"><h3>Vanilla Style</h3>Keeps the classic Minecraft identity</td>
    <td align="center" width="33%"><h3>Lightweight</h3>Designed with performance in mind</td>
    <td align="center" width="33%"><h3>Customizable</h3>Edit the settings and build your own</td>
  </tr>
</table>

## Trailer

<div align="center">

<a href="https://youtu.be/vGlsA-F5WZA"><img src="https://img.youtube.com/vi/vGlsA-F5WZA/hqdefault.jpg" alt="Watch the AziFy Truly Default trailer" width="100%"></a>

<a href="https://youtu.be/vGlsA-F5WZA"><img src="https://img.shields.io/badge/WATCH_TRAILER-cc0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch trailer on YouTube" height="36"></a>

</div>

## Screenshots

<img src="azifyss/ss2.jpg" alt="Screenshot 2" width="100%">
<img src="azifyss/ss3.jpg" alt="Screenshot 3" width="100%">

## Optional Features

These features are disabled by default.

<table>
  <tr>
    <td><img src="azifyss/prev1.png" alt="Feature preview 1"></td>
    <td><img src="azifyss/prev2.png" alt="Feature preview 2"></td>
    <td><img src="azifyss/prev3.png" alt="Feature preview 3"></td>
  </tr>
</table>

## Compatibility

| Minecraft version | Status |
| :-- | :-- |
| Up to 26.50 | Supported |
| 26.60 | In development, coming soon |

| Platform | Listed as supported | Install guide |
| :-- | :-: | :-: |
| Android | Yes | Included |
| Windows | Yes | Included |
| iOS | Yes | Not yet available |
| Linux | Unofficial | Included |

## Installation

> **Important:** Shaders are not officially supported on Minecraft Bedrock. These methods are unofficial. Back up your worlds and game files first.

<details open>
<summary><b>Android</b></summary>

1. Install a [patched Minecraft app](https://devendrn.github.io/renderdragon-shaders/shaders/installation/android#using-patch-app).
2. Import the resource pack and activate it in **Global Resources**.

</details>

<details>
<summary><b>Windows</b></summary>

1. Use [BetterRenderDragon](https://github.com/ddf8196/BetterRenderDragon) to enable MaterialBinLoader.
2. Import the resource pack and activate it in **Global Resources**.

</details>

<details>
<summary><b>Linux (unofficial)</b></summary>

1. Install [mcpelauncher](https://github.com/minecraft-linux/mcpelauncher-ui-manifest).
2. Extract the `material.bin` files from the `.mcpack`, or build them yourself.
3. Replace `<version>` with your game version and back up `mcpelauncher/versions/<version>/assets/renderer/materials/`.
4. Move the new files into that folder.
5. Import the resource pack and activate it in **Global Resources**.

</details>

---

## Customization

Android only (experimental). Requires Termux and MT Manager.

**1. Set up the project in Termux**

```bash
pkg install openjdk-17 git
git clone https://github.com/Aziangelo/AF-TrulyDefault.git
cd AF-TrulyDefault
./setup.sh
```

**2. Connect MT Manager**

Open the side menu, tap the three dots, then **Add local storage**. Select Termux and tap **Use this folder**.

**3. Edit the settings**

Open `AF-TrulyDefault/include/azify/shader_inputs.glsl` and change the values you want.

**4. Build the shader**

```bash
./build.sh                  # all materials
./build.sh -m RenderChunk   # terrain only
```

| Option | Details |
| :-: | :-- |
| `-p` | Target platforms (Android, Windows, iOS, Merged) |
| `-m` | Materials to compile (default: all) |
| `-t` | Compilation threads (default: CPU core count) |

Output: `build/<platform>/`

---

<div align="center">

### Enjoying the shader?

Leave a star and share your screenshots.

<a href="https://github.com/Aziangelo/AF-TrulyDefault"><img src="https://img.shields.io/badge/STAR_ON_GITHUB-f16436?style=for-the-badge" alt="Star on GitHub" height="36"></a>
<a href="https://github.com/Aziangelo/AF-TrulyDefault/issues"><img src="https://img.shields.io/badge/REPORT_A_BUG-2b2b2b?style=for-the-badge" alt="Report a bug" height="36"></a>

Created by [Aziangelo](https://github.com/Aziangelo)

</div>
