# Hyphae brand guide

Hyphae is the network of filaments that feeds a fungus, and it is the sound of the new name.
The brand is **rooted, connected and alive**: a private library that grows with you, links that
reach your devices and friends, and a visualizer that moves with the music.

Tagline: **A living network for your music.**

## Logo

The mark is an **H** made of two mint-to-lime hyphae. The crossbar is a sound wave. Each
filament branches twice and ends in an amber spore tip.

| Asset | File | Use |
| --- | --- | --- |
| App icon | `docs/branding/hyphae-mark.svg` | Rounded forest tile; app icons, avatars, social cards |
| Symbol | `docs/branding/hyphae-mark-transparent.svg` | Transparent mark for dark backgrounds |
| Wordmark (dark) | `docs/branding/hyphae-wordmark.svg` | Lockup for dark backgrounds |
| Wordmark (light) | `docs/branding/hyphae-wordmark-on-light.svg` | Lockup for light backgrounds |
| Banner | `docs/branding/hyphae-banner.svg` / `.png` | README banner and link previews |
| Brand sheet | `docs/branding/brand-sheet.svg` / `.png` | One-page identity overview |

The same icon is built into the product: `apps/desktop/build/icon.svg` (source for the desktop
icons) and `apps/ui/public/hyphae.svg` (web UI, favicon and manifest icons).

Rules:

- Keep clear space around the mark equal to at least the width of one spore tip.
- Do not recolor the filaments, remove the spore tips, or set the mark on busy photos.
- Use the tile or the light wordmark on light backgrounds; never put the mint mark directly on white.
- Minimum size: 24 px for the mark, 120 px wide for the wordmark lockup.

## Colour

| Name | Hex | Role |
| --- | --- | --- |
| Forest Ink | `#071713` | App background, dark surfaces |
| Deep Bark | `#0C241E` | Cards, raised surfaces |
| Hypha Mint | `#5FF5D2` | Primary accent, links, active states |
| Spore Lime | `#D5FB6C` | Secondary accent, glow, gradients |
| Amber Tip | `#FFC66D` | Highlight, warnings, spore tips |
| Mist | `#F2F8F4` | Primary text on dark |
| Lichen | `#9BB8AE` | Secondary text on dark |
| Ink Green | `#04211B` | Text on mint or lime fills |

Filament gradient: `#5FF5D2` → `#93F0A6` → `#D5FB6C` (top-left to bottom-right).
The UI default theme (`midnight` / "Midnight") uses these tokens: `--bg #08120F`, `--bg-2 #0D1A16`, `--panel #111F1A`, `--panel-2 #172A24`, `--panel-3 #20372F`, `--border #22362F`, `--border-strong #37584C`, `--accent #5FF5D2`, `--accent-2 #23C6A2`, `--text #F2F8F4`, `--muted #9BB8AE`. The `light`, `oled`, `neon` and `synthwave` themes remain available in Settings → Appearance.

## Typography

**Manrope** (SIL Open Font License 1.1) is the brand typeface.

- **ExtraBold 800** — wordmark, headings, numbers.
- **SemiBold 600** — buttons, labels, navigation.
- **Medium 500** — body text and captions.

The app UI keeps its system font stack; the brand assets and wordmark use Manrope. The SVG wordmarks use live Manrope text, so install the font or use the PNG exports for production artwork.

## Voice

- **Rooted.** Local-first and private. Say what stays on the device.
- **Connected.** Library, devices and friends. Say "network", "link", "share" plainly.
- **Alive.** A visualizer that moves with the music. Keep copy short and concrete.

Use sentence case for headings and buttons. Use the name **Hyphae** as a proper noun; never
"Hyphae app" in the UI, just "Hyphae".

## Naming

Hyphae is the only public name. Earlier brand names are retired and removed from the code, docs, UI and release assets. Hyphae does not read or copy data from earlier brand folders. Cloud backups use the Hyphae envelope format only.
