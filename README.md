<div align="center">
<img src="Cleanify-text.png" width="740" alt="Cleanify" />
<p><strong>The Spotify desktop, refined.</strong></p>
<p>Glass, precision and calm — a modern theme for the Spotify desktop client, built on Spicetify.</p>
<p>
<a href="https://github.com/Takayashii/Cleanify"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-Takayashii%2FCleanify-181717?logo=github&logoColor=white"></a>
<a href="https://github.com/Takayashii/Cleanify/releases"><img alt="Version" src="https://img.shields.io/badge/Version-1.2.2-4FD8EB?logo=github&logoColor=white"></a>
<a href="https://spicetify.app/docs/getting-started"><img alt="Spicetify" src="https://img.shields.io/badge/Spicetify-Compatible-1DB954?logo=spotify&logoColor=white"></a>
<img alt="Spotify" src="https://img.shields.io/badge/Spotify-Desktop-1DB954?logo=spotify&logoColor=white">
</p>
</div>

<h3 align="center">Features</h3>

<p align="center"><img src="assets/cleanify-showcase.gif" width="100%" alt="Cleanify showcase" /></p>

A full desktop redesign — not a skin. Cleanify rebuilds Spotify around glass, depth and motion, then hands you the controls to make it your own.

#### Look & feel
- Glass surfaces with adjustable blur, brightness, saturation, contrast and opacity.
- Dynamic backgrounds that follow the current track — or your own static image and tint.
- Complete color control: accent, background and a full color theme.
- Border controls (radius, thickness, style, color) and typography for headings, body and lyrics.
- Optional custom window controls and a short Cleanify splash on launch.

#### Player & layout
- Three player modes — Normal, Compact and Modern — plus a floating, auto‑hiding player.
- Cover‑art source, radius and size, glass sliders and a volume slider on the artwork.
- Floating navbar and library with adjustable position, activation size and hover behavior.
- Homepage layout options and a customizable top bar.

#### Right sidebar
- Default, Compact and Modern display modes with backdrop blur and cover‑art sizing.
- A clean vertical stack of cover art, track info and lyrics that blends into the background.

#### Lyrics
- Bundled Spicy Lyrics with sync, minimal and simple modes and selectable animation styles.
- Duet handling, line‑hover highlight and a playback timing offset.
- Cache tools, popup / Fullscreen / Cinema lyrics and a volume control on the artwork.

#### Customization & performance
- A large, live settings panel — changes apply instantly, with no reload.
- Import and export your configuration, and reset color, theme or layout individually.
- A Performance Mode that drops heavy blur, glow, glass and lyrics when you need frames.
- Developer Mode with extra logging and debug utilities for power users.


## What's new (v1.2.2)

**What's new**
- Updated Spicy Lyrics integration with more lyrics options
- More lyrics options, including a custom font
- UI improvements
- Scrolling track title and artist name on the player

**Fixed**
- Performance issues have been resolved
- Default window buttons in Modern navbar mode were still usable while invisible
- Fixed "Add to playlist" button shifting on the player
- Cleanify settings could not be opened in Modern Navbar when the account had no profile picture

## Install

**Spicetify Marketplace** *(recommended)*

1. Install [Spicetify Marketplace](https://github.com/spicetify/marketplace) — it bundles the Spicetify CLI.
2. In Spotify open **Marketplace → Themes**.
3. Search **Cleanify**, click **Install**, then reload when asked.

**Manual**

1. Clone or download this repository.
2. Copy `theme.js`, `user.css`, `color.ini` and `manifest.json` into your Spicetify **Themes\Cleanify** folder (`spicetify -c` shows the path).
3. Apply:

```powershell
spicetify config current_theme Cleanify
spicetify config color_scheme Cleanify
spicetify config inject_css 1 replace_colors 1 inject_theme_js 1
spicetify apply
```

---

## Requirements

- The [Spotify desktop app](https://www.spotify.com/download/).
- [Spicetify](https://spicetify.app/docs/getting-started) installed and configured.
- Don't run a second Spicy Lyrics extension — Cleanify already bundles it.

> Spotify updates occasionally break theming until Spicetify catches up. If something looks off after an update, update Spicetify first.

---

## Credits

- **[sanoojes](https://github.com/sanoojes)** — Cleanify is based on and inspired by the **Lucid** theme.
- **[Spikerko](https://github.com/Spikerko)** — creator of **Spicy Lyrics**, bundled here.
- **[Spicetify](https://github.com/spicetify)** — the platform that makes it all possible.

---

## Contact

- **Portfolio:** [guns.lol/Takayashii](https://guns.lol/Takayashii/)
- **Discord:** [Takayashii](https://discord.com/users/959071719350468619)
- **Issues:** [GitHub Issues](https://github.com/Takayashii/Cleanify/issues)

<p align="right">© 2026 Cleanify.</p>
