# Platinum — Obsidian Theme

A classic Mac OS 7/8/9 inspired theme for Obsidian, recreating the warm gray feel of the Platinum appearance manager.

![Platinum light mode preview](https://raw.githubusercontent.com/cansas/platinum-theme/main/screenshots/light.png)
![Platinum dark mode preview](https://raw.githubusercontent.com/cansas/platinum-theme/main/screenshots/dark.png)

## Features

- **Warm platinum gray palette** — the exact shade of beige-gray from Mac OS 8/9
- **ChicagoFLF font** — Susan Kare's iconic Chicago bitmap font, auto-loaded from CDN
- **Beveled 3D borders** — classic inset/outset edges on panels and controls
- **Striped title bars** — the distinctive horizontal stripe pattern from Mac OS 9
- **Square chrome** — perfectly right-angled windows, sidebars, tabs, and menus
- **Roundrect buttons** — gently rounded rectangle buttons (4px), just like Mac OS 9
- **Pill toggles** — natural slide-switch shape for settings
- **Classic checkboxes** — square boxes with checkmarks
- **⌘ Apple menu** — the Command symbol replaces the default ribbon toggle icon
- **Light + Dark modes** — platinum light and inverted midnight dark

## Installation

### Obsidian Community Themes (coming soon)

1. Open **Settings → Appearance → Themes**
2. Browse for **Platinum** and click **Install and use**

### Manual (BRAT)

If the theme hasn't been accepted to the community store yet:

1. Install the [BRAT](https://obsidian.md/plugins?id=obsidian42-brat) plugin
2. Add `cansas/platinum-theme` as a Beta Theme
3. Enable **Platinum** in **Settings → Appearance → Themes**

### Manual (local)

1. Download `manifest.json` and `theme.css` from the [latest release](https://github.com/cansas/platinum-theme/releases/latest)
2. Create a folder `Platinum` under your vault's `.obsidian/themes/` directory
3. Place both files in that folder
4. Enable the theme in **Settings → Appearance → Themes**

## Fonts

The theme loads **ChicagoFLF** (a free revival of Apple's Chicago bitmap font by Robin Casberry) via @font-face from the [system7.css](https://github.com/opencoca/system7.css) project CDN. The font is loaded with `font-display: swap`, so text renders in the fallback font immediately and swaps to Chicago once downloaded.

**Fallback chain:** Chicago → Charcoal → Geneva → Helvetica Neue → sans-serif

**Editor font:** Iowan Old Style → Palatino → Georgia → serif

**Monospace:** Monaco → Menlo → SF Mono → monospace

To use Chicago locally, install ChicagoFLF from the [system7.css fonts directory](https://github.com/opencoca/system7.css/tree/main/fonts) via Font Book. The @font-face rule will serve as a fallback.

## Development

```bash
git clone https://github.com/cansas/platinum-theme.git
cd platinum-theme
# Edit theme.css, then copy to your vault:
cp theme.css /path/to/your/vault/.obsidian/themes/Platinum/
```

### Release process

```bash
# Bump version in manifest.json
# Then tag and push:
git tag v1.0.0
git push origin v1.0.0
```

The GitHub Action will create a release with `manifest.json` and `theme.css` attached.

## Credits

- **ChicagoFLF** font by Robin Casberry, loaded from the [system7.css](https://github.com/opencoca/system7.css) project
- **Chicago typeface** originally designed by Susan Kare for Apple Computer
- Inspired by the Platinum appearance manager from Mac OS 8 and Mac OS 9

## License

MIT
