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

<p align="center"><img src="assets/cleanify-showcase.gif" width="100%" alt="Cleanify showcase" /></p>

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
