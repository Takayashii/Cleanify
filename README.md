<div align="center">

  <img src="assets/dock-navbar.gif" width="900" alt="Cleanify — floating dock navbar"/>

  <br/><br/>

  <h1>Cleanify</h1>
  <p><em>Spotify, reimagined.</em></p>

  <p>A glass‑first, deeply customizable theme for the Spotify desktop client, built on <b>Spicetify</b>.<br/>
  Install it once — then make it yours.</p>

  <p>
    <a href="https://github.com/Takayashii/Cleanify"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-Takayashii%2FCleanify-181717?logo=github&logoColor=white"></a>
    <a href="https://spicetify.app/docs/getting-started"><img alt="Spicetify" src="https://img.shields.io/badge/Spicetify-Compatible-1DB954?logo=spotify&logoColor=white"></a>
    <img alt="Spotify" src="https://img.shields.io/badge/Spotify-Desktop-1DB954?logo=spotify&logoColor=white">
  </p>
</div>

---

## A quick look

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/live-updates.gif" alt="Live updates"/>
      <br/><sub><b>Live updates</b><br/>Change a setting and watch it happen — no reloads.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/lyrics-integration.gif" alt="Spicy Lyrics"/>
      <br/><sub><b>Spicy Lyrics</b><br/>Synced, animated lyrics inside Now Playing.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/canvas-features.gif" alt="Canvas"/>
      <br/><sub><b>Canvas</b><br/>Artwork that spills across the whole view.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/cleanify-settings.gif" alt="Cleanify Settings"/>
      <br/><sub><b>Cleanify Settings</b><br/>Every corner of the UI, tuned to taste.</sub>
    </td>
  </tr>
</table>

---

## What it is

Cleanify swaps Spotify's stock chrome for a calm, glass‑first interface — floating player, blurred surfaces, a live settings panel and lyrics baked right in — while keeping everything you already use exactly where you expect it.

It's not a set‑and‑forget skin. A big, real‑time settings panel lets you reshape the player, the sidebar, backgrounds, typography and colors without touching a line of CSS.

---

## What you get

**Looks**
- Glass surfaces with adjustable blur, brightness, saturation, contrast and opacity.
- Dynamic, track‑following backgrounds — or your own static image and tint.
- Full accent/background color control, borders, radii and typography.

**Player & layout**
- Three player modes — Normal, Compact, Modern — plus floating and auto‑hide.
- Right sidebar in Default, Compact or Modern, with its own blur and cover‑art sizing.
- Floating, movable navbar and library with fine‑grained position and hover behavior.
- Optional custom window controls on desktop.

**Lyrics**
- Bundled Spicy Lyrics with minimal and simple modes and selectable animation styles.
- Duet handling, line‑hover highlight, timing offset and cache tools.

**Performance**
- A Performance Mode that drops heavy blur, glow, glass and lyrics when you want frames.
- Import/export of your whole configuration, plus per‑area resets.

---

## Install

**Spicetify Marketplace (recommended)**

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

## Say hello

Questions, ideas or screenshots of your setup? Reach out:

- **Portfolio:** [guns.lol/Takayashii](https://guns.lol/Takayashii/)
- **Discord:** [Takayashii](https://discord.com/users/959071719350468619)
- **Issues:** [GitHub Issues](https://github.com/Takayashii/Cleanify/issues)

<p align="right">© 2026 Cleanify.</p>
