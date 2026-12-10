# Half-Life — Design System

## Intent

A high-signal dark theme where amber does the work a HUD does: everything is warm black, and the interface speaks in a single instrument color. Text is amber-tinted bone so long reads stay comfortable, and the logo orange is kept for rare emphasis.

## Palette roles

| Role | Color | Use |
|---|---:|---|
| Warm Black | `#120d08` | terminal and application background |
| Deep Black | `#0c0805` | shell cards, bars, popovers |
| Void | `#070403` | wells and sunken areas |
| Panel Black | `#1f160d` | raised panels |
| Selection Bronze | `#3a2610` | selected rows and ranges |
| Bronze | `#7a5a30` | borders, separators, comments |
| Lit Amber | `#ffc766` | normal text |
| Pale Amber | `#ffe9c2` | high-emphasis text and cursor |
| HUD Amber | `#ffa000` | focus, active edge, primary signal |
| Lambda Orange | `#fb7e14` | rare emphasis |
| Hazard Red | `#ff4a2e` | errors and destructive actions |
| Medkit Green | `#8fc24f` | success and live state |
| Suit Blue | `#4a86b8` | information and links |

## State language

- **Normal:** amber-tinted text on warm black, `#7A5A30` borders.
- **Focus:** `#FFA000` edge, the single instrument color.
- **Selected:** `#3A2610` fill with `#FFE9C2` text.
- **Error and warning:** `#FF4A2E` for errors and `#FFD24A` for warnings, clearly apart from the amber identity.

## Measured contrast (WCAG)

| Pair | Colors | Ratio |
|---|---|---:|
| text | `#ffc766` on `#120d08` | 12.5:1 |
| high-emphasis text | `#ffe9c2` on `#120d08` | 16.3:1 |
| focus and active edges | `#ffa000` on `#120d08` | 9.5:1 |
| comments | `#a87020` on `#120d08` | 4.6:1 |
| errors | `#ff4a2e` on `#120d08` | 5.8:1 |
| success | `#8fc24f` on `#120d08` | 9.2:1 |
| warnings | `#ffd24a` on `#120d08` | 13.4:1 |
| information | `#4a86b8` on `#120d08` | 5.0:1 |

## Wallpapers

Two original 4K (`3840×2160`) plates: a suit HUD (health, suit, ammo, pickup history, crosshair) and a giant typographic lambda in logo orange with a soft halo. The lambda is a plain Greek letter; the game's logo is not reproduced.

## Boundaries

Half-Life does not modify shell layout, plugin selection, keybindings or application behavior. It is a standard Omarchy 4.5+ theme directory that relies on Omarchy's native template lifecycle: everything is generated from `colors.toml`, and no executable file is shipped.
