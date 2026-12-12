<div align="center">

# Midnight Clean

**A transparent Discord theme built on Midnight. Solid popouts, readable text, Windows-style title bar.**

![Version](https://img.shields.io/badge/version-4.1.0-78e6ff?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-18a9c3?style=for-the-badge)
![Clients](https://img.shields.io/badge/clients-Vencord%20%7C%20BetterDiscord%20%7C%20Vesktop-12879e?style=for-the-badge)

<!-- Add a screenshot at assets/preview.png and it will show here -->
<img src="assets/preview.png" alt="Midnight Clean preview" width="860">

</div>

---

## Table of contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Transparent window with Windhawk](#transparent-window-with-windhawk-recommended)
- [Customization](#customization)
- [Troubleshooting](#troubleshooting)
- [Repository layout](#repository-layout)
- [Credits](#credits)

## Features

- **Transparent background.** The app, server list, channel list and chat sit on a light see-through tint. There is no blur and no glass effect.
- **Solid where it matters.** Popouts, menus, tooltips, modals, the settings screen and the profile card stay opaque, so text never ghosts through.
- **Readable by default.** Timestamps, muted channels and offline members are brighter, and dark role colours are lifted so they stay visible.
- **Fixed APP / BOT tags.** Dark text on the cyan tag instead of an empty box.
- **Windows-style title bar.** 46 x 32 minimize, maximize and close buttons, with a red close hover.
- **Easy to tune.** The tint strength is one number per panel (see [Customization](#customization)).

## Requirements

| Item | Notes |
| --- | --- |
| Windows 10 or 11 (64-bit) | Needed for the Windhawk step. The CSS itself works on any OS. |
| A client that loads custom CSS | [Vencord](https://vencord.dev), [Vesktop](https://github.com/Vencord/Vesktop) or [BetterDiscord](https://betterdiscord.app) |
| Internet connection | The theme imports Midnight from refact0r's GitHub Pages |

## Installation

### Option A: Vencord / Vesktop

1. Download [`midnight-clean.theme.css`](midnight-clean.theme.css).
2. Open Discord, then **Settings > Vencord > Themes**.
3. Click **Open Themes Folder** and drop `midnight-clean.theme.css` into it.
4. Back in the Themes tab, switch **Midnight Clean** on.

### Option B: BetterDiscord

1. Download [`midnight-clean.theme.css`](midnight-clean.theme.css).
2. Open Discord, then **Settings > Themes > Open Themes Folder**.
3. Drop the file in and switch **Midnight Clean** on.

### Option C: Online link (auto-updates)

Upload the repo to GitHub, then paste this link into **Vencord > Themes > Online Themes** (or add it as an `@import` in your own CSS):

```text
https://raw.githubusercontent.com/YOUR-USERNAME/YOUR-REPO/main/midnight-clean.theme.css
```

> Replace `YOUR-USERNAME` and `YOUR-REPO` with your own.

## Transparent window with Windhawk (recommended)

The CSS makes every panel transparent, but Windows still has to draw something behind the Discord window. [Windhawk](https://windhawk.net) with the **Translucent Windows** mod does that, with an acrylic effect.

### Step 1. Install Windhawk

Download it from [windhawk.net](https://windhawk.net) and run the installer, or use winget:

```powershell
winget install RamenSoftware.Windhawk
```

### Step 2. Install the Translucent Windows mod

1. Open **Windhawk** and go to **Explore**.
2. Search for **Translucent Windows**.
3. Open the mod and click **Install**, then accept the prompt.

### Step 3. Add Discord and paste the settings

1. Open the installed **Translucent Windows** mod and go to the **Advanced** tab.
2. Add **Discord.exe** so the mod is applied to Discord.
3. Paste the settings JSON below, or copy it from [`windhawk/translucent-windows.json`](windhawk/translucent-windows.json), then save.
4. Fully quit Discord (tray icon, **Quit Discord**) and start it again.

<details>
<summary><b>Click to show the settings JSON</b></summary>

```json
{"RenderingMod.ThemeBackground":1,"RenderingMod.SysColors":0,"RenderingMod.AccentColorControls":1,"BackgroundEffects.type":"acrylicblur","BackgroundEffects.AccentBlurBehind":"3A232323","FlyoutsEffects":1,"type":"none","AccentBlurBehind":"3A232323","ImmersiveDarkTitle":0,"ExtendFrame":0,"CornerOption":"default","RainbowSpeed":1,"TitlebarColor.ColorTitlebar":0,"TitlebarColor.RainbowTitlebar":0,"TitlebarColor.titlerbarstyles_active":"FF0000","TitlebarColor.titlerbarstyles_inactive":"00FFFF","TitlebarTextColor.ColorTitlebarText":0,"TitlebarTextColor.RainbowTextColor":0,"TitlebarTextColor.titlerbarcolorstyles_active":"FF0000","TitlebarTextColor.titlerbarcolorstyles_inactive":"00FFFF","BorderColor.ColorBorder":0,"BorderColor.RainbowBorder":0,"BorderColor.borderstyles_active":"FF0000","BorderColor.borderstyles_inactive":"00FFFF","RuledPrograms[0].target":"Notepad.exe","RuledPrograms[0].RenderingMod.ThemeBackground":1,"RuledPrograms[0].RenderingMod.AccentColorControls":1,"RuledPrograms[0].BackgroundEffects.type":"acrylicblur","RuledPrograms[0].BackgroundEffects.AccentBlurBehind":"3A232323","RuledPrograms[1].target":"Discord.exe","RuledPrograms[1].RenderingMod.ThemeBackground":1,"RuledPrograms[1].RenderingMod.AccentColorControls":1,"RuledPrograms[1].BackgroundEffects.type":"acrylicblur","RuledPrograms[1].BackgroundEffects.AccentBlurBehind":"3A232323","RuledPrograms[1].type":"acrylicblur","RuledPrograms[1].AccentBlurBehind":"3A232323","RuledPrograms[1].ImmersiveDarkTitle":0,"RuledPrograms[1].ExtendFrame":0,"RuledPrograms[1].CornerOption":"smallround","RuledPrograms[1].RainbowSpeed":1,"RuledPrograms[1].TitlebarColor.ColorTitlebar":0,"RuledPrograms[1].TitlebarColor.RainbowTitlebar":0,"RuledPrograms[1].TitlebarColor.titlerbarstyles_active":"FF0000","RuledPrograms[1].TitlebarColor.titlerbarstyles_inactive":"00FFFF","RuledPrograms[1].TitlebarTextColor.ColorTitlebarText":0,"RuledPrograms[1].TitlebarTextColor.RainbowTextColor":0,"RuledPrograms[1].TitlebarTextColor.titlerbarcolorstyles_active":"FF0000","RuledPrograms[1].TitlebarTextColor.titlerbarcolorstyles_inactive":"00FFFF","RuledPrograms[1].BorderColor.ColorBorder":0,"RuledPrograms[1].BorderColor.RainbowBorder":0,"RuledPrograms[1].BorderColor.borderstyles_active":"FF0000","RuledPrograms[1].BorderColor.borderstyles_inactive":"00FFFF"}
```

</details>

> **Using Vesktop or another client?** The Discord rule in the JSON targets `Discord.exe`. Change `RuledPrograms[1].target` to your client's executable name (for example `vesktop.exe`) and add that name to the mod's process list as well.

> **Menu names can differ** between Windhawk versions. If you cannot find a tab, look for the mod's settings or advanced section.

## Customization

Open `midnight-clean.theme.css` and edit these values.

| What | Where | Tip |
| --- | --- | --- |
| Panel transparency | `--bg-1`, `--bg-2`, `--bg-3` in the `COLORS` section | The last number is alpha. `0` is fully clear, `1` is solid. |
| Chat and member list tint | `READABILITY OVER THE WALLPAPER` | Raise `0.55` if text is hard to read. |
| Accent colour | `--accent-1` to `--accent-5` | Any hex colour works. |
| Role colour brightness | `brightness(1.5)` | Lower it to about `1.25` if names look washed out. |
| Quest card | Last section, commented block | Remove the comment markers to hide it. |
| Spacing between panels | `--gap` | Smaller means a tighter layout. |

## Troubleshooting

**The window is dark but not see-through.** The Windhawk step is missing or Discord was not restarted. Check that `Discord.exe` is included and quit Discord from the tray.

**Something is still see-through or missing.** Discord renames its CSS classes often. Press `Ctrl + Shift + I`, use the element picker on the broken part, and open an issue with its class name.

**The theme does not load.** Check your internet connection (the theme imports Midnight online) and confirm the file ends in `.theme.css`.

**Windhawk is not available on my system.** Windhawk needs Windows 10 or newer, 64-bit. Without it, the CSS still works but the window background will not be see-through.

## Repository layout

```text
.
├── midnight-clean.theme.css          # the theme
├── windhawk/
│   └── translucent-windows.json      # Windhawk mod settings
├── assets/
│   └── preview.png                   # your screenshot (add it)
└── README.md
```

## Credits

- Made by **Unknown Tech**, [unknown-technology.com](https://unknown-technology.com).
- Built on [midnight-discord](https://github.com/refact0r/midnight-discord) by refact0r.
- Window effects by the **Translucent Windows** mod for [Windhawk](https://windhawk.net).

This is an unofficial project and is not affiliated with Discord Inc. Custom client modifications are against Discord's Terms of Service, so use them at your own risk.
