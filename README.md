# Catppuccin Frost

Catppuccin Mocha under frosted glass, with a matching bloom for every
wallpaper: sharp focus artwork, translucent panels, and blurred accents drawn
from each artwork's own colours and motifs.

![Catppuccin Frost](preview.png)

## Install

```sh
omarchy theme install https://github.com/wicky14/omarchy-catppuccin-frost-theme
```

## Update

```sh
omarchy theme update
```

## Remove

```sh
omarchy theme remove catppuccin-frost
```

## The theme

- Catppuccin Mocha palette, unchanged: deep base `#1e1e2e`, lavender-white text
  `#cdd6f4`, blue accent `#89b4fa`, and the full Mocha accent range.
- Frosted shell surfaces: the bar, popups, menus, notifications, launcher,
  tooltip and polkit card are translucent, so Hyprland's blur shows the
  wallpaper through them.
- Glassy windows: transparent terminals and windows with compositor blur.
- Four still wallpapers, each with blurred motif echoes derived from the
  artwork itself layered around a sharp focus artwork:
  - **1-totoro** — soft ghost Totoro silhouettes and fuzzy soot-sprite clusters
    in lavender and purple (`#d8abf0`, `#cda5d5`, `#b191d3`).
  - **2-waves** — mauve-to-blue wave-line echoes above and below the sharp wave
    band, following the artwork's own left-to-right gradient (`#b8b3e6`,
    `#9fa9d8`, `#7395b9`).
  - **3-blue-eye** — radial blue light streaks bursting outward from the
    mandala, in the artwork's monochrome blues (`#8abbe6`, `#6e93b6`,
    `#56708d`).
  - **omarchy** — soft pixel-block clusters on the wordmark's block grid plus
    a blurred wordmark glow, in the logo blues (`#88b3f9`, `#92c0ff`,
    `#51668f`).
- Animated backgrounds: matching intros for `1-totoro`, `2-waves` and
  `3-blue-eye`, plus a looping `1-totoro`.

The main artwork is never blurred; only the added bloom around it is. The lock
screen stays almost opaque on purpose, so a locked session does not show the
windows behind it.

### Glass

The frosting needs Hyprland blur and Omarchy's glassy modes:

```sh
omarchy hyprland window transparency glassy
omarchy bar background glassy
```

To make the surfaces more or less frosty, edit the `background-alpha` values in
`shell.toml` and re-apply the theme with `omarchy theme set "Catppuccin Frost"`.

| Surface | Alpha |
| --- | --- |
| Bar | 0.40 |
| Popups | 0.55 |
| Notifications | 0.58 |
| Menu | 0.58 |
| Launcher | 0.50 |
| Tooltip | 0.72 |
| Polkit | 0.74 |
| Lock | 0.88 |

## Palette

| Role | Colour |
| --- | --- |
| Background | `#1e1e2e` |
| Foreground | `#cdd6f4` |
| Accent | `#89b4fa` |
| Magenta | `#f5c2e7` |
| Red | `#f38ba8` |
| Yellow | `#f9e2af` |
| Green | `#a6e3a1` |
| Cyan | `#94e2d5` |
| Mauve (icons) | `#cba6f7` |

## Wallpaper

The wallpapers and animated backgrounds are modified versions of the artwork
bundled with Omarchy's stock Catppuccin theme; the blurred bloom overlays were
made for Catppuccin Frost. The underlying artwork belongs to its original
authors and is **not** covered by this theme's MIT license — see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). If you are an author and would
like it removed, open an issue.

## License

[MIT](LICENSE) © 2026 wicky14
