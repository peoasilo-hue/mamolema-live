# Mamolema Live design system

A dark, broadcast-style look: deep pitch greens, gold for anything that matters, and Anton for big numbers and headings. The site is dark-only on purpose (`color-scheme: dark`).

All values live as CSS custom properties in the `:root` block at the top of the main `<style>` in `index.html`. Use the tokens. If a value isn't on a scale below, add a token rather than typing a number.

## Colour

| Role | Token | Use |
|---|---|---|
| Surfaces | `--shade` `--deep` `--bg` `--bg2` `--bg3` `--bg4` | Darkest to lightest. Page is `--bg`, cards are `--bg2`, raised controls and chat inputs are `--bg3`/`--bg4`. Header and ticker use `--shade`. |
| Pitch | `--pitch` `--pitch-hi` | Bright greens for scoreboards, heroes and your own chat bubbles. |
| Form fields | `--field` | Background of every input, select and textarea. |
| Text | `--ink` `--mut` `--dim` | Main, secondary, tertiary. `--dim` reaches 4.5:1 on `--bg` up to `--bg4`; don't put it on `--pitch`. |
| Text on gold or ink | `--on-accent` | Dark text on gold buttons, badges and the toast. |
| Lines | `--line` `--edge` | `--line` divides content. `--edge` outlines form fields (3:1 against cards). |
| Tints | `--tint-1` `--tint-2` `--tint-3` | Light washes of ink for stripes, hover and neutral badges. |
| Gold | `--gold` + `--gold-a08/a15/a35/a50` | The one accent: active tab, primary button, scores, highlights. Transparent steps for washes and borders. |
| Red | `--red` `--red-strong` `--red-text` | `--red` for icons and bars. White text sits on `--red-strong` (5.1:1). Red text on cards uses `--red-text`. |
| Blue, green, yellow | `--blue` `--grn` `--yel` + `-text`, `-a20` | Status colours: protests, wins, yellow cards. |
| WhatsApp | `--wa` | Share and send buttons with white text (5.2:1). |
| Flag stripe | `--flag-yellow/green/blue/red` | Only the header stripe and committee card band. |
| Overlays | `--scrim-1/2/3`, `--shade-a15/a35/a75`, `--deep-a60` | Dimming behind sheets, captions on photos, secondary buttons. |

Team colours come from the database (`teams/*.color`). Fan name colours are the `FCOL` palette in the script. Both are content, not part of the system.

## Type

- **Display:** `--disp` (Anton, weight 400 only). Use it for page titles, section headings, team names, scores, clocks and primary buttons. Always uppercase.
- **Body:** `--body` (Inter). Use it for everything else, including chat names.
- **Sizes:** `--fs-xs` 12 · `--fs-sm` 13 · `--fs-md` 14 · `--fs-base` 16 · `--fs-lg` 18 · `--fs-xl` 20 · `--fs-2xl` 24 · `--fs-3xl` 28 · `--fs-4xl` 34 · `--fs-5xl` 40. Nothing smaller than 12px. Big hero numbers and titles use `clamp()` so they scale with the phone width.
- **Letter-spacing:** `--ls-1` .4px · `--ls-2` .6px · `--ls-3` 1px · `--ls-4` 2px. Use it only on uppercase text.
- **Form fields are always 16px**, or iPhone Safari zooms in when someone taps them.

## Headings

- **Page title** (`.pghead h1`): display font, two tones. The last word is wrapped in `<i>` to turn it gold ("Log *Standings*").
- **Section heading** (`.sec > h2`, `.ch2`): display font with a skewed gold bar and a gold wash fading right. Use it for every section inside a page. The optional count or note after it goes in `<small>`.
- **Card heading** (`.help h3`, `.panel2 .ch2`): a smaller version of the section heading.

## Shape

- **Radius:** `--r-xs` 4 (badges, skewed labels) · `--r-sm` 6 (tags) · `--r-md` 10 (buttons, inputs, list rows) · `--r-lg` 14 (cards, panels) · `--r-xl` 18 (heroes, bottom sheet) · `--r-full` (pills). Use `50%` for circles.
- **Elevation:** `--sh-1` for chat bubbles, `--sh-2` for cards and panels, `--sh-3` for the hero and sheets.

## Spacing

The scale runs `--sp-1` to `--sp-13`: 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 28, 32, 48 px. Row padding is usually `--sp-5 --sp-6`, card padding `--sp-6` to `--sp-8`, and section gaps `--sp-11`.

## Components

- **Button `.btn`:** secondary. Translucent dark, `--line` border, 46px tall.
- **Primary `.btn.pri`:** gold, `--on-accent` text, display font in capitals at `--fs-lg`. Use one per view for the main action.
- **Danger `.btn.dan`:** outline in `--red-a60` with `--red-text`.
- **Small `.btn.sm`** and **link `.link`** are for minor actions. Disabled buttons drop to 50% opacity.
- **Inputs:** one style for every input, select and textarea: `--field`, `--edge` border, `--r-md`, 16px, at least 44px tall. Scoped rules may only change layout (flex, width, padding). The chat composer textarea is the one exception: a pill on `--bg4`.
- **Badges:** skewed, `--r-xs`. Gold for status, `--red-strong` for live.
- **Navigation:** scrolls sideways. A fade on an edge means there are more tabs that way.
- **Focus:** a 3px gold outline, never removed.
- **Tap targets:** 44px minimum.
