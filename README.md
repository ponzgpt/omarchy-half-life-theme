# Half-Life

An amber-on-black Omarchy 4.5+ theme in the colors of Half-Life 1: the suit HUD's #FFA000, lambda-logo orange and warm black.

![Half-Life desktop preview](preview.png)

## Character

- **Warm black** — `#120D08` and `#070403` keep the glow of amber text without glare.
- **HUD amber** — `#FFA000` is the game's own HUD color and drives focus, active edges and the cursor.
- **Logo orange** — `#FB7E14` comes from the lambda logo and is used sparingly for emphasis.
- **Amber-tinted text** — `#FFC766` and `#FFE9C2` read as lit phosphor, not paper.

## Palette

![Half-Life Base24 palette card](palette-card.png)

Canonical colors live in [`colors.toml`](colors.toml) with 24/24 Base24 parity in [`half-life-base24.yaml`](half-life-base24.yaml) and the design notes in [`DESIGN.md`](DESIGN.md).

## Wallpapers

Two original 4K (`3840×2160`) plates: a suit HUD (health, suit, ammo, pickup history, crosshair) and a giant typographic lambda in logo orange with a soft halo. The lambda is a plain Greek letter; the game's logo is not reproduced.

![Half-Life wallpaper contact sheet](wallpaper-contact-sheet.jpg)

## Installation

Install directly from GitHub on Omarchy 4.5+:

```bash
omarchy theme install https://github.com/javierponz/omarchy-half-life-theme
```

## Provenance

**Verified**: the game's default HUD color is `hud_color 255 160 0` (`#ffa000`). **Measured, approximate**: lambda-logo orange `#fb7e14` / `#f37b21`, taken from vector redraws of the logo (there is no official brand guide). Everything else is interpretation for terminals.

## License

[MIT](LICENSE). Fan-made and not affiliated with Valve; "Half-Life" appears only as text.
