<div align="center">

# 🌙 Midnight Clean

**A see-through Discord theme with solid popouts, readable text and a Windows-style title bar.**

![Version](https://img.shields.io/badge/version-4.1.0-78e6ff?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-18a9c3?style=for-the-badge)
![Clients](https://img.shields.io/badge/clients-Vencord%20%7C%20BetterDiscord%20%7C%20Vesktop-12879e?style=for-the-badge)

[**⬇️ Download**](midnight-clean.theme.css) · [**🚀 Quick start**](#-quick-start) · [**🎨 Customize**](#-customize) · [**🛠️ Help**](#-troubleshooting)

<!-- Add a screenshot at assets/preview.png and it will show here -->
<img src="assets/preview.png" alt="Midnight Clean preview" width="860">

</div>

---

## ✨ Features

| | Feature | What you get |
| --- | --- | --- |
| 🪟 | **See-through background** | A light tint on the app, server list, channel list and chat |
| 🧱 | **Solid popups** | Menus, tooltips, modals, settings and profile cards stay opaque |
| 👀 | **Readable text** | Brighter timestamps, muted channels, offline members and dark role colours |
| 🏷️ | **Fixed APP / BOT tags** | Dark text on a cyan tag instead of an empty box |
| ❌ | **Windows-style buttons** | 46 x 32 minimize, maximize and close, with a red close hover |
| 🎚️ | **Easy tuning** | One number per panel controls the tint strength |

## 🚀 Quick start

1. **Install the theme** (required).
2. **Set up Windhawk** (optional, Windows only). This lets you see through the Discord window itself, with an acrylic blur.

### What you need

- A client that loads custom CSS: [Vencord](https://vencord.dev), [Vesktop](https://github.com/Vencord/Vesktop) or [BetterDiscord](https://betterdiscord.app)
- An internet connection (the theme imports Midnight online)
- Windows 10 or 11, 64-bit (only for the Windhawk step)

## 📦 Step 1: Install the theme

Pick **one** option.

<details open>
<summary><b>Vencord / Vesktop</b></summary>

1. Download [`midnight-clean.theme.css`](midnight-clean.theme.css).
2. In Discord, go to **Settings > Vencord > Themes**.
3. Click **Open Themes Folder** and drop the file in.
4. Back in the Themes tab, switch **Midnight Clean** on.

</details>

<details>
<summary><b>BetterDiscord</b></summary>

1. Download [`midnight-clean.theme.css`](midnight-clean.theme.css).
2. In Discord, go to **Settings > Themes > Open Themes Folder**.
3. Drop the file in and switch **Midnight Clean** on.

</details>

<details>
<summary><b>Online link (updates automatically, Vencord)</b></summary>

Paste this into **Vencord > Themes > Online Themes**, or add it as an `@import` in your own CSS:

```text
https://raw.githubusercontent.com/rajdev-m/Midnight-Clean/main/midnight-clean.theme.css
```

</details>

## 🪟 Step 2: Make the window see-through (optional)

The theme makes Discord's panels transparent, but Windows still has to draw something behind them. [Windhawk](https://windhawk.net) with the **Translucent Windows** mod does that.

### 1. Install Windhawk

Download it from [windhawk.net](https://windhawk.net), or run:

```powershell
winget install RamenSoftware.Windhawk
```

### 2. Install the mod

Open Windhawk, go to **Explore**, search for **Translucent Windows** and click **Install**.

### 3. Apply the settings

> [!WARNING]
> Pasting these settings replaces your current Translucent Windows settings, so back them up first. They include a rule for **Notepad** as well as Discord.

1. Open the installed mod and go to the **Advanced** tab.
2. Add **Discord.exe** to the mod's process list.
3. Paste the JSON below (also in [`windhawk/translucent-windows.json`](windhawk/translucent-windows.json)) and save.
4. Quit Discord from the tray icon, then open it again.

<details>
<summary><b>Show settings JSON</b></summary>

```json
{"RenderingMod.ThemeBackground":1,"RenderingMod.SysColors":0,"RenderingMod.AccentColorControls":1,"BackgroundEffects.type":"acrylicblur","BackgroundEffects.AccentBlurBehind":"3A232323","FlyoutsEffects":1,"type":"none","AccentBlurBehind":"3A232323","ImmersiveDarkTitle":0,"ExtendFrame":0,"CornerOption":"default","RainbowSpeed":1,"TitlebarColor.ColorTitlebar":0,"TitlebarColor.RainbowTitlebar":0,"TitlebarColor.titlerbarstyles_active":"FF0000","TitlebarColor.titlerbarstyles_inactive":"00FFFF","TitlebarTextColor.ColorTitlebarText":0,"TitlebarTextColor.RainbowTextColor":0,"TitlebarTextColor.titlerbarcolorstyles_active":"FF0000","TitlebarTextColor.titlerbarcolorstyles_inactive":"00FFFF","BorderColor.ColorBorder":0,"BorderColor.RainbowBorder":0,"BorderColor.borderstyles_active":"FF0000","BorderColor.borderstyles_inactive":"00FFFF","RuledPrograms[0].target":"Notepad.exe","RuledPrograms[0].RenderingMod.ThemeBackground":1,"RuledPrograms[0].RenderingMod.AccentColorControls":1,"RuledPrograms[0].BackgroundEffects.type":"acrylicblur","RuledPrograms[0].BackgroundEffects.AccentBlurBehind":"3A232323","RuledPrograms[1].target":"Discord.exe","RuledPrograms[1].RenderingMod.ThemeBackground":1,"RuledPrograms[1].RenderingMod.AccentColorControls":1,"RuledPrograms[1].BackgroundEffects.type":"acrylicblur","RuledPrograms[1].BackgroundEffects.AccentBlurBehind":"3A232323","RuledPrograms[1].type":"acrylicblur","RuledPrograms[1].AccentBlurBehind":"3A232323","RuledPrograms[1].ImmersiveDarkTitle":0,"RuledPrograms[1].ExtendFrame":0,"RuledPrograms[1].CornerOption":"smallround","RuledPrograms[1].RainbowSpeed":1,"RuledPrograms[1].TitlebarColor.ColorTitlebar":0,"RuledPrograms[1].TitlebarColor.RainbowTitlebar":0,"RuledPrograms[1].TitlebarColor.titlerbarstyles_active":"FF0000","RuledPrograms[1].TitlebarColor.titlerbarstyles_inactive":"00FFFF","RuledPrograms[1].TitlebarTextColor.ColorTitlebarText":0,"RuledPrograms[1].TitlebarTextColor.RainbowTextColor":0,"RuledPrograms[1].TitlebarTextColor.titlerbarcolorstyles_active":"FF0000","RuledPrograms[1].TitlebarTextColor.titlerbarcolorstyles_inactive":"00FFFF","RuledPrograms[1].BorderColor.ColorBorder":0,"RuledPrograms[1].BorderColor.RainbowBorder":0,"RuledPrograms[1].BorderColor.borderstyles_active":"FF0000","RuledPrograms[1].BorderColor.borderstyles_inactive":"00FFFF"}
```

</details>

> [!TIP]
> **Using Vesktop or another client?** Change `RuledPrograms[1].target` to its program name (for example `vesktop.exe`) and add that name to the process list too.
>
> Menu names can differ between Windhawk versions.

## 🎨 Customize

Open `midnight-clean.theme.css` and edit these values.

| I want to change... | Edit this | Tip |
| --- | --- | --- |
| Panel transparency | `--bg-1`, `--bg-2`, `--bg-3` (in `COLORS`) | Last number: `0` is clear, `1` is solid |
| Chat and member list tint | `READABILITY OVER THE WALLPAPER` | Raise `0.55` if text is hard to read |
| Accent colour | `--accent-1` to `--accent-5` | Any hex colour works |
| Role colour brightness | `brightness(1.5)` | Try `1.25` if names look washed out |
| Quest card | Commented block in the last section | Remove the comment markers to hide it |
| Space between panels | `--gap` | Smaller means a tighter layout |

## 🛠️ Troubleshooting

<details>
<summary><b>The window is dark but not see-through</b></summary>

Check that Windhawk is set up and `Discord.exe` is in the process list, then quit Discord from the tray and reopen it.

</details>

<details>
<summary><b>Something looks broken or is still see-through</b></summary>

Discord renames its CSS classes often. Press `Ctrl + Shift + I`, pick the broken part with the element picker, and open an issue with its class name.

</details>

<details>
<summary><b>The theme does not load</b></summary>

Check your internet connection and make sure the file name ends in `.theme.css`.

</details>

<details>
<summary><b>I can't use Windhawk</b></summary>

Windhawk needs 64-bit Windows 10 or newer. The theme still works without it, but the window itself won't be see-through.

</details>

## 📁 Repository layout

```text
.
├── midnight-clean.theme.css          # the theme
├── windhawk/
│   └── translucent-windows.json      # Windhawk mod settings
├── assets/
│   └── preview.png                   # your screenshot (add it)
└── README.md
```

## 💙 Credits

- Made by **Unknown Tech**, [unknown-technology.com](https://unknown-technology.com)
- Built on [midnight-discord](https://github.com/refact0r/midnight-discord) by refact0r
- Window effects by the **Translucent Windows** mod for [Windhawk](https://windhawk.net)

> [!CAUTION]
> This is an unofficial project, not affiliated with Discord Inc. Custom client modifications are against Discord's Terms of Service, so use them at your own risk.
