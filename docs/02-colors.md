# Colors

Dark theme only — 1132 Fixer does not support a light theme. All values live in [`../tokens/colors.json`](../tokens/colors.json); this page is the only place hex values should be written. Everywhere else, reference the token name.

## Palette

| Token | Hex | Role |
|---|---|---|
| `background` | `#0F1724` | App window / page background |
| `surface` | `#202B3D` | Cards, panels, list rows |
| `surface-modal` | `#2A2530` | Modals/dialogs — a distinct, warmer elevation tier (see note below) |
| `primary` | `#2E78D6` | CTAs, links, active/focused states, selection |
| `success` | `#3CCF6E` | Passed checks, "supported" tags, positive status |
| `warning` | `#FFB547` | Caution states, non-blocking issues |
| `error` | `#EF5350` | Failed checks, "unsupported" tags, destructive actions |
| `text-primary` | `#F5F7FA` | Primary text on `background`/`surface` |
| `text-secondary` | `#9AA5B4` | Secondary/muted text, captions, placeholders |
| `text-on-primary` | `#FFFFFF` | Label or glyph on a `primary` or status fill |
| `border` | `#33415A` | Card/input borders, dividers |
| `overlay` | `rgba(15,23,36,0.72)` | Scrim behind modals |
| `gradient-brand-start` / `gradient-brand-end` | `#FFD24C` / `#E8552A` | Logo wordmark gradient — logo/icon use only, never UI |

`text-primary` on `background` and `surface` both exceed WCAG AA (4.5:1) for body text; verify any new color pairing against [`09-accessibility.md`](09-accessibility.md) before shipping.

## `surface-modal`: why it's separate

The shipped Report-a-bug dialog uses a warmer, slightly plum-toned dark (`#2A2530`) instead of the app's navy `surface`. This is treated as an **intentional elevation tier** — modals sit visually apart from the main window — rather than normalized away. Any new modal/dialog should use `surface-modal`, not `surface`.

## Usage rules

- `primary` is reserved for interactive elements (buttons, links, focus rings, active tab/selection). Never use it for large decorative fills.
- `success` / `warning` / `error` communicate **status only** — a check result, a tag, a validation message. Don't use them as generic accent colors.
- `gradient-brand-*` tokens exist only for reproducing the logo wordmark in icons/marketing assets. Never apply the gradient to UI text, buttons, or backgrounds.

## States

Derive interactive states from base tokens rather than adding new hardcoded colors:

- **Hover**: `primary` at 90% opacity, or `surface` lightened ~6%.
- **Pressed**: `primary` at 80% opacity, or `surface` lightened ~3%.
- **Disabled**: `text-secondary` for label, `border` for outline, no fill.
- **Focus ring**: 2px `focus` where the product's token file defines it (macOS app, Windows app), otherwise 2px `primary` (Chrome extension, website). See [`09-accessibility.md`](09-accessibility.md).

## Windows shipped palette

The Windows app ([`platforms/windows.md`](platforms/windows.md)) ships a
navy-only overlay of this palette, recorded in
[`../tokens/windows.json`](../tokens/windows.json). It keeps every role above
but uses two navy surface tiers instead of the plum `surface-modal`, and
slightly brighter interactive and status values for contrast on the darker
surfaces. These are the only other hex values allowed outside this file's
palette table.

| Windows token | Hex | Role |
|---|---|---|
| `background` | `#0F1724` | Window background (same as `background`) |
| `surface` | `#172235` | Panels, summary strips, dialogs |
| `surface-2` | `#1D2A3F` | Second elevation tier |
| `surface-modal` | `#1D2A3F` | Modal surface. On Windows it has the `surface-2` value, so the plum base value never reaches the Windows app |
| `surface-hover` / `surface-pressed` | `#243550` / `#293D5B` | Hover and pressed fills |
| `border` / `border-strong` | `#2B3D57` / `#3B5578` | Dividers, control outlines / emphasis |
| `text-primary` / `text-secondary` / `text-muted` | `#F5F7FB` / `#A8B5C7` / `#7F8DA1` | Body, secondary, quiet text |
| `primary` / `primary-hover` / `primary-pressed` | `#2676D8` / `#196FD6` / `#286BC2` | Fills under white text only: the Fix now and other primary buttons, the selected rating, the on state of a switch. White on each is at least 4.5:1 (4.50 / 4.90 / 5.29). Do not use them as a text, icon or indicator colour on the dark surfaces |
| `primary-text` | `#679FE4` | Accent text, links, icons and non-text indicators (progress, spinner, active dot, focus outline) on the dark surfaces. At least 4.5:1 on `background`, `surface`, `surface-2` and `surface-hover` (6.55 / 5.81 / 5.26 / 4.50) |
| `focus` | `#71AFFF` | Focus ring colour (2px ring on a 2px `background` gap) |
| `success` / `warning` / `error` | `#2BC66D` / `#F3B84A` / `#F05D67` | Status only |
| `overlay` | `rgba(15,23,36,0.72)` | Scrim (same as `overlay`) |
| `explore-accent` / `explore-accent-text` | `#3A82F7` / `#8FB6F5` | Explore dialog only: hero outline and glow, badge text |
| `explore-hero-start` / `explore-hero-end` / `explore-hero-text` | `#1F2E4C` / `#1B2740` / `#A9BEDE` | Explore dialog only: hero fill (top to bottom) and its description text |
| `explore-violet` / `explore-purple` | `#7C6BF0` / `#A855D6` | Explore dialog only: edge colour of the second and third destination rows |
| `explore-border` | `rgba(122,148,190,0.34)` | Explore dialog only: card outline |

The `explore-*` values record what the Windows app ships in one dialog. Do not
use them for a new surface. A tint of a token (for example a hover fill) is
mixed from the token in the stylesheet with `color-mix`; it is not a token.

Contrast (WCAG 2.x relative luminance): `text-secondary` `#A8B5C7` is 8.6:1
on `background` and 7.7:1 on `surface`; `text-muted` `#7F8DA1` is 5.3:1 on
`background` and 4.7:1 on `surface` — all at or above AA (4.5:1) for body
text. White on `primary` is 4.0:1, so `primary` fills carry 14px/600 labels
(large-text threshold 3:1) and are never used for body-size regular text.

## macOS shipped palette

The macOS app ([`platforms/macos.md`](platforms/macos.md)) ships a dedicated
overlay for **The Repair Record** workspace, recorded in
[`../tokens/macos.json`](../tokens/macos.json). It reuses the canonical
`background`, `surface`, `surface-modal`, `text-primary`, `text-secondary`,
`border`, `success`, `warning`, `overlay`, and `gradient-brand-*` tokens while
providing explicit interactive, control-boundary, and contrast-corrected
roles so small text Meets WCAG AA (`>= 4.5:1`) and non-text control boundaries
meet `>= 3:1` against dark surfaces withoutchanging Windows, website, or
extension appearance.

| macOS token | Hex | Role |
|---|---|---|
| `background` | `#0F1724` | Main window background |
| `surface` | `#202B3D` | Record rows, panels, secondary surfaces |
| `surface-modal` | `#2A2530` | Sheets and modal surfaces |
| `surface-hover` / `surface-pressed` | `#26344A` / `#1B2636` | Row and secondary control hover / pressed fills |
| `text-primary` / `text-secondary` | `#F5F7FA` / `#9AA5B4` | Primary and secondary copy |
| `border` / `border-control` | `#33415A` / `#718399` | Structural rule dividers / interactive control & primary button boundary |
| `primary` / `primary-hover` / `primary-pressed` | `#235FA8` / `#286AB5` / `#1D508D` | Filled primary action (one per context) |
| `link` / `focus` | `#8DBCF2` | Inline links and 2pt focus ring (with 2pt `background` gap) |
| `success` / `warning` / `error` | `#3CCF6E` / `#FFB547` / `#FF7875` | Semantic status only (always paired with symbol + text) |
| `overlay` | `rgba(15,23,36,0.72)` | Modal scrim |
| `gradient-brand-start` / `gradient-brand-end` | `#FFD24C` / `#E8552A` | Approved brand wordmark / icon asset only |

Contrast notes: `primary` (`#235FA8`) with `text-primary` (`#F5F7FA`) and
`error` (`#FF7875`) on `background`/`surface` correct small-text contrast
defects from the base palette (`>= 4.5:1`). Because dark `primary` fill alone
has low boundary contrast against `surface`, primary buttons and interactive
controls also pair with `border-control` (`#718399`, `>= 3:1` non-text
contrast).

## Future light theme

Not planned currently — product ships dark-only. If a light theme is requested later, derive it as a parallel token set (`background-light`, `surface-light`, etc.) rather than replacing dark values.
