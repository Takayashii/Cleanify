<div align="center">
  <img src="Cleanify-text.png" width="760" alt="Cleanify" />
  <p><strong>A clean, modern and futuristic theme for the Spotify desktop client.</strong></p>
  <p>Glass surfaces, a floating player, a fully custom settings panel and integrated Spicy Lyrics.</p>

  <p>
    <a href="https://github.com/Takayashii/Cleanify"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-Takayashii%2FCleanify-181717?logo=github&logoColor=white"></a>
    <a href="https://spicetify.app/docs/getting-started"><img alt="Spicetify" src="https://img.shields.io/badge/Spicetify-Compatible-1DB954?logo=spotify&logoColor=white"></a>
    <img alt="Spotify" src="https://img.shields.io/badge/Spotify-Desktop-1DB954?logo=spotify&logoColor=white">
  </p>
</div>

<br />

## Overview

Cleanify is a full desktop redesign for Spotify built on [Spicetify](https://spicetify.app). It replaces the stock look with a clean, glass-first interface while keeping everything you know about Spotify in place: browsing, library, queue, lyrics and playback.

It ships with a large, live settings panel, so almost every part of the UI can be tuned without editing CSS. The bundled Spicy Lyrics integration brings animated, synced lyrics to the Now Playing view, Fullscreen and Cinema mode, and the optional Modern right-sidebar mode turns the Now Playing panel into a clean vertical stack of cover art, track info and lyrics.

The goal is simple: make Spotify feel premium, calm and personal, out of the box and without a heavy setup.

## Preview

<div align="center">
  <img src="assets/dock-navbar.gif" width="880" alt="Modern dock navbar" />
  <p><strong>Modern dock navbar</strong> — a floating, auto-hiding glass dock.</p>
</div>

<br/>

<div align="center">
  <img src="assets/live-updates.gif" width="880" alt="Live updates" />
  <p><strong>Live updates</strong> — tweak the theme and see changes instantly, no reloads.</p>
</div>

<br/>

<div align="center">
  <img src="assets/lyrics-integration.gif" width="880" alt="Spicy Lyrics integration" />
  <p><strong>Spicy Lyrics</strong> — synced, animated lyrics built into the player.</p>
</div>

<br/>

<div align="center">
  <img src="assets/canvas-features.gif" width="880" alt="Canvas artwork" />
  <p><strong>Canvas</strong> — full-bleed artwork blended seamlessly into the layout.</p>
</div>

<br/>

<div align="center">
  <img src="assets/cleanify-settings.gif" width="880" alt="Cleanify settings panel" />
  <p><strong>Cleanify Settings</strong> — tune almost everything without touching a line of CSS.</p>
</div>

## Highlights

- **Glass-first design** with blurred surfaces, optional UI tinting and dynamic or static backgrounds.
- **Deep customization** through the built-in Cleanify Settings panel, with import and export of your configuration.
- **Three player layouts** - Normal, Compact and Modern - plus a floating player and floating navbar.
- **Right sidebar modes** - Default, Compact and Modern - with backdrop filters and cover-art sizing.
- **Integrated Spicy Lyrics** with minimal and simple modes, duet handling, timing offset and cache controls.
- **Layout controls** for the homepage, library, top bar and now-playing view.
- **Performance Mode** for turning off the expensive blur, glow and glass effects when you need frames.
- **Marketplace ready**, so installing and updating is a single click.

## Feature overview

### Look and feel

- Clean layout and minimal chrome across the client.
- Glass surfaces with adjustable blur, brightness, saturation, contrast and opacity.
- Dynamic background that follows the current track, or a static image / solid color.
- UI tinting and a full color-theme section with accent and background pickers.
- Border controls: radius, thickness, style and color.
- Typography controls: heading font, body font, custom Spicy Lyrics font and a system-font fallback.
- Optional custom window controls on supported desktop clients.
- A short Cleanify splash screen on launch.

### Player

- Player modes: **Normal**, **Compact** and **Modern**.
- Make the player floating, or let it auto-hide.
- Cover art display source, radius and size controls.
- New glass-like slider styling with adjustable slider height and a volume slider on the artwork.
- Timeline can sit outside the media box, in the NowBar header.
- Scaling and scrolling effects on the media box.
- Hide extra controls, remove the "Next up" text and toggle the floating Next Song card.
- Lock the media box size in Compact Mode.

### Navigation and layout

- Floating navbar with adjustable position, activation size and hover behavior.
- Auto-hide navbar and auto-hide library panel.
- New homepage layout option with paired cards.
- Global top-bar customization, including the Marketplace-aware nav styling.
- Configurable settings access point, so Cleanify Settings opens where you expect.
- Floating, movable settings modal.

### Right sidebar / Now Playing

- Sidebar display modes: **Default**, **Compact** and **Modern**.
- Position, sizing and compact-width controls.
- Backdrop filters for the sidebar, including a dedicated compact blur.
- Rounded, clipped glass panel that blends into the background.
- Now Playing lyrics card placed inside the panel, with a soft fade so it blends into the track info below.

### Lyrics (Spicy Lyrics)

- Synced, animated lyrics bundled with the theme.
- Minimal Lyrics Mode and Simple Lyrics Mode with selectable text animation styles.
- Duet line padding so two voices read as separate columns.
- Line hover highlight and lyric font controls.
- Playback timing offset in milliseconds.
- Optional volume control on the artwork in Fullscreen, Cinema View and Popup Lyrics.
- Disable the popup lyrics window, hide the sidebar card when no lyrics exist, or disable sidebar lyrics entirely.
- Cache tools: clear the lyrics cache, clear the current song's cached lyrics, or upload and reset TTML.

### Performance and advanced

- **Performance Mode** disables blur, glow, glass effects and Spicy Lyrics to reduce load.
- Developer Mode with extra logging and debug utilities.
- Import and export your configuration as a file.
- Individual resets for color, theme and layout.

## Requirements

- The [Spotify desktop app](https://www.spotify.com/download/).
- [Spicetify](https://spicetify.app/docs/getting-started) installed and configured for your Spotify version.

Spotify updates can change internal UI and APIs, which may temporarily affect themes until Spicetify catches up. If something breaks after a Spotify update, update Spicetify first.

Cleanify is designed for the desktop client. Custom transparent window controls rely on desktop-native services and fall back to Spotify's own controls where unavailable.

## Install

### Spicetify Marketplace (recommended)

1. Install [Spicetify Marketplace](https://github.com/spicetify/marketplace) (it bundles the Spicetify CLI).
2. Open Spotify, then open **Marketplace** and go to **Themes**.
3. Search for **Cleanify** and click **Install**.
4. Reload Spotify when prompted.

### Manual installation

1. Download the repository as a ZIP, or clone it.
2. Copy `theme.js`, `user.css`, `color.ini` and `manifest.json` into the **Cleanify** folder inside your Spicetify **Themes** directory.
   Find your configuration location with `spicetify -c`.
3. Apply the theme:

```powershell
spicetify config current_theme Cleanify
spicetify config color_scheme Cleanify
spicetify config inject_css 1 replace_colors 1 inject_theme_js 1
spicetify apply
```

If another theme is currently active, switching `current_theme` to Cleanify is enough. Do not run a second copy of Spicy Lyrics as a separate extension while Cleanify is active, since the theme already bundles it.

## First launch

On first launch Cleanify shows a short splash screen and applies its default preset. Open **Cleanify Settings** from the access point you configured (by default, the profile menu) to browse every option.

New installations start from the author's preset. Your existing settings and layouts are kept on update. Use **Reset Theme**, **Reset Color** or the layout reset when you want to start fresh, and use **Export Configuration** before large changes if you want a restore point.

Settings are stored locally in the Spotify client. Exported configuration files contain appearance and layout settings only, not account identifiers, tokens, library lists or listening history.

## Configuration at a glance

The settings panel is grouped into these sections:

| Section | What it controls |
| --- | --- |
| **Colors** | Accent and background colors, UI tinting, color theme |
| **Background** | Dynamic / static background, custom image, blur, brightness, saturation, contrast |
| **Player** | Player mode, floating player, cover art, sliders, timeline, effects |
| **Next Song Card** | Show / hide, floating behavior, size, spacing and pairing |
| **Right Sidebar** | Display mode, position, compact width, backdrop filters |
| **Under Main View** | Library panel, homepage layout, global nav / top bar |
| **UI Settings** | Borders, typography, window controls, modal and access point |
| **Modal Settings** | Floating or docked settings modal |
| **Advanced** | Developer Mode, import / export, resets, performance |

## Update and uninstall

- **Marketplace:** update Cleanify from the Themes page when a new version is available.
- **Manual:** replace the four theme files with the new versions and run `spicetify apply`.
- **Uninstall:** switch to another theme (or restore your previous Spicetify backup), then remove the **Cleanify** folder from your Themes directory if you no longer need it.

## Compatibility

- Works with Spicetify Marketplace and standard Spicetify CLI setups.
- Bundles Spicy Lyrics; avoid installing a second lyrics extension at the same time.
- Coexists with other Spicetify extensions, but heavy visual extensions may stack blur and hurt performance - use Performance Mode if needed.

## Credits

Cleanify would not exist without the work of these people:

- **[sanoojes](https://github.com/sanoojes)** - Cleanify is based on and inspired by the **Lucid** theme.
- **[Spikerko](https://github.com/Spikerko)** - creator of **Spicy Lyrics**, which is bundled with Cleanify.
- **[Spicetify](https://github.com/spicetify)** - the platform that makes desktop theming possible.

## Contact and support

- **Website / portfolio:** [guns.lol/Takayashii](https://guns.lol/Takayashii/)
- **Discord:** [Takayashii](https://discord.com/users/959071719350468619)
- **Issues:** [GitHub Issues](https://github.com/Takayashii/Cleanify/issues)

For the fastest help, include your Spotify version, Spicetify version and a short description of the problem.

<p align="right">© 2026 Cleanify.</p>
