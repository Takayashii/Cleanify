<div align="center">
<img src="Cleanify-text.png" width="740" alt="Cleanify" />
<p><strong>The Spotify desktop, refined.</strong></p>
<p>Glass, precision and calm — a modern theme for the Spotify desktop client, built on Spicetify.</p>
<p>
<a href="https://github.com/Takayashii/Cleanify"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-Takayashii%2FCleanify-181717?logo=github&logoColor=white"></a>
<a href="https://github.com/Takayashii/Cleanify/releases"><img alt="Version" src="https://img.shields.io/badge/Version-1.1.1-4FD8EB?logo=github&logoColor=white"></a>
<a href="https://spicetify.app/docs/getting-started"><img alt="Spicetify" src="https://img.shields.io/badge/Spicetify-Compatible-1DB954?logo=spotify&logoColor=white"></a>
<img alt="Spotify" src="https://img.shields.io/badge/Spotify-Desktop-1DB954?logo=spotify&logoColor=white">
</p>
</div>

<p align="center"><img src="assets/features-title.svg" width="300" alt="Features" /></p>

<p align="center"><em>Every capture below is the real theme in action.</em></p>

<table>
  <tr>
    <td width="55%" align="center" valign="middle">
      <img src="assets/live-updates.gif" alt="Live updates" width="100%" />
    </td>
    <td width="45%" valign="middle">
      <h3>Live Updates</h3>
      <p>Every setting applies the instant you change it — colors, blur, layout and lyrics, with no reload and no restart.</p>
    </td>
  </tr>
  <tr>
    <td width="45%" valign="middle">
      <h3>Built-in Spicy Lyrics</h3>
      <p>Seamless integration with <strong>Spicy Lyrics</strong> — synced animation, duet handling, timing offset and cache tools, matching the translucent, futuristic aesthetic of the theme.</p>
    </td>
    <td width="55%" align="center" valign="middle">
      <img src="assets/lyrics-integration.gif" alt="Spicy Lyrics Integration" width="230" />
    </td>
  </tr>
  <tr>
    <td width="55%" align="center" valign="middle">
      <img src="assets/canvas-features.gif" alt="Canvas artwork" width="100%" />
    </td>
    <td width="45%" valign="middle">
      <h3>Canvas Artwork</h3>
      <p>Full-bleed canvas artwork that blends into the layout, with dynamic backgrounds that follow the current track.</p>
    </td>
  </tr>
  <tr>
    <td width="45%" valign="middle">
      <h3>Deep Customization</h3>
      <p>A live settings panel for colors, backgrounds, player and sidebar modes, typography and borders — introduced in <code>v1.1.0</code>, with import/export and per-area resets.</p>
    </td>
    <td width="55%" align="center" valign="middle">
      <img src="assets/cleanify-settings.gif" alt="Cleanify Settings" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="55%" align="center" valign="middle">
      <img src="assets/dock-navbar.gif" alt="Floating dock navbar" width="100%" />
    </td>
    <td width="45%" valign="middle">
      <h3>Floating Dock Navbar</h3>
      <p>A slim, auto‑hiding dock that keeps navigation out of the way and appears exactly when you need it.</p>
    </td>
  </tr>
</table>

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
