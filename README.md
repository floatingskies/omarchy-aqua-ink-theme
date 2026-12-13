# Aqua Ink — an Omarchy theme

A light theme for [Omarchy](https://omarchy.org/) that pairs Mac OS Aqua's
pinstripe chrome and glossy blue with the black ink and flat spot colors of a
comic page: near-white window surfaces, ink-black text, a saturated Aqua blue,
and print-like reds, cyans and magentas.

Four animated wallpapers ship with it.

## Install

```bash
omarchy theme install https://github.com/floatingskies/omarchy-aqua-ink-theme
```

Omarchy names a theme after its repository, so this one installs as
**Omarchy Aqua Ink Theme**. To keep the plain **Aqua Ink** name, clone it
yourself:

```bash
git clone https://github.com/floatingskies/omarchy-aqua-ink-theme \
  ~/.config/omarchy/themes/aqua-ink
omarchy theme set aqua-ink
```

To update later: `omarchy theme update`.

Animated backgrounds are drawn by OWE, which Omarchy 4.6 installs by default.
Without it the shell falls back to stills only.

## Palette

Aqua's neutrals with comic ink on top. `foreground` is 14.8:1 on the
background; `accent`, `dark_foreground` and the terminal colors stay above 3:1
so they read as text and borders on the light surface.

| Role       | Color     |                                       |
| ---------- | --------- | ------------------------------------- |
| Background | `#f2f3f5` | Aqua pinstripe gray                   |
| Foreground | `#1e1f26` | Comic ink                             |
| Accent     | `#0066cc` | Aqua blue                             |
| Selection  | `#b9d7f7` | Highlighted text                      |
| Red        | `#c62828` | Spot red                              |
| Orange     | `#c75b12` | Spot orange                           |
| Yellow     | `#a87400` | Darkened ochre, legible on light gray |
| Green      | `#2e7d32` | Spot green                            |
| Cyan       | `#0e7c86` | Spot cyan                             |
| Blue       | `#0066cc` | Aqua blue                             |
| Magenta    | `#c2185b` | Spot magenta                          |
| Brown      | `#8a5a2b` | Ink brown                             |

Terminals, Neovim, VS Code, btop, the shell, the boot splash and the rest are
generated from `colors.toml`.

## Backgrounds

All four are 1920×1080 H.264 clips with no audio, meant to loop silently behind
the desktop.

| File                           | Length |
| ------------------------------ | ------ |
| `backgrounds/1-buizel.mp4`          | 2.3 s  |
| `backgrounds/2-animatic.mp4`        | 23.6 s |
| `backgrounds/3-comic-loop.mp4`      | 8.8 s  |
| `backgrounds/4-tails-underwater.mp4` | 5.5 s  |

**Tails Underwater** is the default. Cycle them with `omarchy theme bg next`,
pick one with `omarchy theme bg set <path>`, or open the background switcher.

## Credits

The Aqua palette follows Apple's Human Interface Guidelines for the classic
light appearance. Wallpapers are included for personal use and remain the
property of their respective creators.
