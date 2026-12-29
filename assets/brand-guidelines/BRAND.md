# SHAJEDUZZAMAN ENAN — Brand Guidelines

**Identity:** Student · Independent Developer · AI & Systems Builder · **Initials:** E.D.S.R.C · **Tagline:** LEARN. BUILD. VERIFY. EVOLVE.
This is a personal developer identity, not a company brand. Direction: Obsidian Black x Premium Gold.

## Meaning
The E.D.S.R.C monogram sets the five initials as a stacked lockup (E.D.S. over R.C) in a chamfered octagonal frame. Letters are built from straight strokes with 45-degree chamfers, each period is a gold square, and a rule ending in a gold diamond closes the second line. The initials are used exactly as supplied; no expansion is implied.

## Logo family (assets/brand)
| File | Use |
|---|---|
| `logo.svg` | Primary emblem: monogram with orbital rings. Profile pages, large hero use |
| `logo-wordmark.svg` | Horizontal symbol + name. Website headers, banners |
| `logo-stacked.svg` | Vertical lockup. Presentations, posters |
| `monogram.svg` | E.D.S.R.C lockup in its frame. Avatars, small marks |
| `favicon.svg` | Simplified lead mark "E." with heavy strokes, legible at 16 px |
| `avatar.svg` | 500 x 500 profile avatar, no portrait |

## Correct use
- Keep clear space of at least 1/4 of the symbol's height on every side.
- Place logos on Obsidian (`#050505`), Room Dark (`#111111`) or Elevated Dark (`#0D0D0E`).
- Minimum size: monogram 32 px, wordmark 160 px wide, favicon 16 px.

## Incorrect use
Do not recolor, add cyan/blue/purple/pink accents, stretch, rotate, outline, add heavy glow or drop shadows, place on busy photos or light backgrounds, or redraw the E.D.S.R.C letters.

## Color
| Name | Hex | Role |
|---|---|---|
| Obsidian Black | `#050505` | Dominant background |
| Room Dark | `#111111` | Raised surfaces, gradient center |
| Elevated Dark | `#0D0D0E` | Panels, headers |
| Primary Gold | `#FFD600` | Primary accent, marks |
| Hover Gold | `#FFDC64` | Hover states |
| Active Gold | `#FFE04D` | Active states, gradient highlight |
| Light Brass | `#EBD17A` | Text, fine highlights |
| Dark Brass | `#AA8529` | Borders, grids, gradient shadow |
| Firefly Yellow | `#FFEA00` | Rare emphasis |

Gold gradient: `#FFE04D` → `#FFD600` → `#AA8529` → `#FFD600` at 135 degrees. Black is the foundation; gold is the accent.

## Typography
Display: Oxanium Bold in wide-tracked capitals; its chamfered forms echo the monogram (web stack `Oxanium, Segoe UI, sans-serif`). Technical text: JetBrains Mono (`JetBrains Mono, Consolas, monospace`). Both are SIL OFL fonts. All lettering inside the SVG assets is outlined from oxanium-latin-700-normal.woff2 and jetbrains-mono-latin-400-normal.woff2, so assets never depend on installed fonts.

## Spacing and layout
Scale (px): 4, 8, 12, 16, 24, 32, 48, 64, 96. Radius: 4, 8, 12, 24. Fine 1.5 to 2 px brass borders, gold corner brackets, 48 px engineering grid at 13% opacity.

## Backgrounds
Radial Room Dark to Obsidian with the grid for large canvases. Headers and the footer carry their own dark panel so they stay readable in GitHub light and dark themes.

## Motion
Animation is SMIL only and never flashes: letters draw in once, a light sweep crosses the monogram, frame nodes pulse softly, rings orbit slowly, and rules carry a travelling highlight. Moving overlays are hidden when the viewer prefers reduced motion. PNG exports show the finished, static state.

## Social media
Each platform has its own composition. LinkedIn and X keep text away from the lower-left avatar overlap. YouTube keeps all identity inside the central 1546 x 423 safe area. Story keeps the top and bottom 250 px free.

## GitHub README
```markdown
<p align="center"><img src="assets/brand/banner.png" alt="Shajeduzzaman Enan" width="100%"></p>
<img src="assets/headers/01-about-me.svg" alt="About me">
<img src="assets/readme/divider.svg" alt="" width="100%">
```
Use only the assets that improve readability.

## Export standards
SVG: well-formed, explicit width/height and viewBox, unique ids, no scripts, no foreignObject, no external resources. PNG: rasterized with CairoSVG at the exact canvas size (logos at 2x), true alpha, favicons from `favicon.svg` at 16/32/48/64, `favicon.ico` with those four sizes, `icon-192.png`, `icon-512.png` and `apple-touch-icon.png` use the full monogram on an opaque Obsidian square.
