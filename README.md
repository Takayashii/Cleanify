<div align="center">
<img src="cleanify-icon.png" width="120" alt="Cleanify" />
<h1>Cleanify</h1>
<p><strong>The Spotify desktop, refined.</strong></p>
<p>Glass, precision and calm — a modern theme for the Spotify desktop client, built on Spicetify.</p>
<p>
<a href="https://github.com/Takayashii/Cleanify"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-Takayashii%2FCleanify-181717?logo=github&logoColor=white"></a>
<a href="https://spicetify.app/docs/getting-started"><img alt="Spicetify" src="https://img.shields.io/badge/Spicetify-Compatible-1DB954?logo=spotify&logoColor=white"></a>
<img alt="Spotify" src="https://img.shields.io/badge/Spotify-Desktop-1DB954?logo=spotify&logoColor=white">
</p>
</div>

<br/>

<img src="assets/dock-navbar.gif" width="100%" alt="Cleanify — floating dock navbar"/>

---

## Gallery

<table>
<tr>
<td width="34%" align="center" valign="middle">
<img src="assets/lyrics-integration.gif" width="200" alt="Spicy Lyrics"/>
</td>
<td width="66%" valign="middle">
<h3>Spicy Lyrics</h3>
<p>Synced, animated lyrics that live right inside Now Playing. Minimal and simple modes, selectable animation styles, duet handling, a playback timing offset and cache tools — all built in.</p>
<p><sub>Also available in Fullscreen, Cinema View and Popup Lyrics.</sub></p>
</td>
</tr>
</table>

<table>
<tr>
<td width="33%" align="center" valign="top">
<img src="assets/live-updates.gif" width="100%" alt="Live updates"/>
<br/><sub><strong>LIVE UPDATES</strong><br/>See every change the moment you make it.</sub>
</td>
<td width="33%" align="center" valign="top">
<img src="assets/canvas-features.gif" width="100%" alt="Canvas"/>
<br/><sub><strong>CANVAS</strong><br/>Artwork that spills across the whole view.</sub>
</td>
<td width="33%" align="center" valign="top">
<img src="assets/cleanify-settings.gif" width="100%" alt="Cleanify Settings"/>
<br/><sub><strong>SETTINGS</strong><br/>Tune the entire UI, no CSS required.</sub>
</td>
</tr>
</table>

---

## Features

<table>
<tr>
<td width="50%" valign="top">
<p><sub><strong>SURFACES</strong></sub><br/>
Glass panels with tunable blur, brightness, saturation, contrast and opacity.</p>
<p><sub><strong>BACKGROUNDS</strong></sub><br/>
Artwork that follows the track — or your own static image and tint.</p>
<p><sub><strong>TYPE & COLOR</strong></sub><br/>
Full accent and background control, borders, radii and custom fonts.</p>
</td>
<td width="50%" valign="top">
<p><sub><strong>PLAYER & LAYOUT</strong></sub><br/>
Normal, Compact and Modern modes; floating and auto‑hide.</p>
<p><sub><strong>SIDEBAR</strong></sub><br/>
Default, Compact or Modern, with its own blur and cover‑art sizing.</p>
<p><sub><strong>PERFORMANCE</strong></sub><br/>
One switch drops blur, glow, glass and lyrics to protect your frame rate.</p>
</td>
</tr>
</table>

---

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
