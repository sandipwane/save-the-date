# Taste spec — extracted from raphaelsalaja.com (all pages)

Source: live HTML and CSS of all 28 pages, read on 2026-12-13. Values are verbatim from the stylesheets.
Pages: home, `/skills`, 9 `/work/*` experiments, 16 `/library/*` essays. Sections 1–9 cover the home page. Sections 10–15 cover the inner pages.

## 1. The idea

- One column. One font. One size. No hero, no nav, no images.
- Hierarchy comes from **weight and grey level only**. Never from size.
- The page is a letter: a bio paragraph, then plain lists.
- Colour appears only in 14px logos inside the text.
- Motion is small, fast, and only on hover.

## 2. Layout

| Rule | Value |
|---|---|
| Column width | `min(640px, 100% - 48px)` |
| Page padding | `96px 0 64px` (top `64px` under 640px) |
| Gap between major blocks | `96px` desktop, `64px` mobile |
| Gap inside intro (name → bio) | `24px` |
| Gap between bio paragraphs | `12px` |
| Section heading → list | `16px` |
| List row gap | `4px` |
| List row padding | `10px 12px`, with list margin `0 -12px` |

The negative margin is the key trick. Row text aligns with the column edge. The hover background extends 12px past it.

All spacing sits on a 4px grid: 4, 8, 12, 16, 24, 48, 64, 96.

## 3. Type

- Font: **Allo** variable, the "Friendly" build. Free under SIL OFL 1.1. Source: github.com/joshpuckett/allo, npm `allo-font`.
- Weight is set with `font-variation-settings: "wght" 400, "opsz" 14`, and `font-optical-sizing: none`.
- Mono: Roboto Mono. Used only for code.
- Base: `14px / 20px`. Body prose: `14px / 24px`.
- Weights: 400 on home, 450 for article body, 500 for name and headings. 600 appears only inside demos.
- `h1`, `h2`, list titles are all 14px. Headings differ by weight 500 only.
- `text-wrap: balance` on headings. `text-wrap: pretty` on paragraphs.
- `-webkit-font-smoothing: antialiased`. Tabular numerals on `<time>`.

## 4. Colour

Pure neutral greys. No tint. 12 steps, mirrored for dark mode.

```css
:root {
  --gray-1:#fff;    --gray-2:#fafafa; --gray-3:#f0f0f0; --gray-4:#e7e7e7;
  --gray-5:#dfdfdf; --gray-6:#d6d6d6; --gray-7:#c9c9c9; --gray-8:#b3b3b3;
  --gray-9:#7e7e7e; --gray-10:#727272; --gray-11:#4f4f4f; --gray-12:#080808;
  --shadow-strength:1;
  color-scheme: light dark;
}
@media (prefers-color-scheme: dark) {
  :root {
    --gray-1:#080808; --gray-2:#101010; --gray-3:#1a1a1a; --gray-4:#232323;
    --gray-5:#2a2a2a; --gray-6:#343434; --gray-7:#444;    --gray-8:#5f5f5f;
    --gray-9:#6d6d6d; --gray-10:#7d7d7d; --gray-11:#bcbcbc; --gray-12:#fff;
    --shadow-strength:3;
  }
}
:root {
  --text-primary:    var(--gray-12);
  --text-secondary:  color-mix(in oklab, var(--gray-12) 80%, var(--gray-11));
  --text-tertiary:   var(--gray-11);
  --text-quaternary: var(--gray-10);
  --background-primary:   var(--gray-1);
  --background-secondary: var(--gray-2);
  --background-tertiary:  var(--gray-3);
  --border-primary:   color-mix(in oklab, var(--gray-12) 7%,  transparent);
  --border-secondary: color-mix(in oklab, var(--gray-12) 12%, transparent);
  --border-strong:    color-mix(in oklab, var(--gray-12) 24%, transparent);
  --accent: #ff001f;
  --shadow-raised:
    0 0 0 1px var(--border-secondary),
    0 1px 2px  oklch(0 0 0 / calc(4% * var(--shadow-strength))),
    0 4px 12px oklch(0 0 0 / calc(3% * var(--shadow-strength)));
}
```

Usage rules:

- Text uses three levels: primary (titles, first bio line), secondary (bio), tertiary (role, descriptions).
- Borders are the text colour at 7 / 12 / 24 % alpha. They adapt to dark mode for free.
- Accent red appears only in `::selection`, at 28 % alpha.
- Shadows are a 1px ring plus two very soft drops. Dark mode triples their strength.

## 5. Motion

```css
--ease-out-cubic: cubic-bezier(.215,.61,.355,1);
--ease-out-quart: cubic-bezier(.165,.84,.44,1);
--ease-smooth:    cubic-bezier(.19,1,.22,1);
--ease-snappy:    cubic-bezier(.175,.885,.32,1.1);
--duration-quick:.1s; --duration-snappy:.22s; --duration-smooth:.3s; --duration-swift:.8s;
```

- Colour and background changes: `.22s ease`.
- Press: `scale: .98` in `.1s`.
- Popovers enter from `opacity 0; translate 0 4px; scale .96`, with an `80ms` delay.
- Hover effects sit inside `@media (hover: hover)`. Touch devices get none.
- `prefers-reduced-motion: reduce` zeroes every transition and animation.
- Smooth scroll only when motion is allowed.

## 6. Components

**Inline link**
- Inherits text colour.
- Underline `1px`, colour `--border-strong`, offset `3px`.
- Hover darkens the underline to `--text-tertiary`. Text does not change.

**Inline logo mark** (the signature detail)
- `14px` square, radius `3.5px`, `vertical-align: -2px`, `margin-right: 5px`.
- Shadow `0 1px 2px #0000003d, 0 0 0 .5px #0000001f`.
- Inner highlight `inset 0 0 0 .5px #ffffff2e` via `::after`.
- Stacked marks overlap by `-9px` and spread to `-3px` on hover.
- Name and mark sit in `white-space: nowrap`, so they never split across lines.

**Hover preview card**
- `256px` wide, radius `10px`, `--shadow-raised`, positioned `10px` above the link.
- Fake browser toolbar: three `6px` dots (`#ff5f57 #febc2e #28c840`) and a pill address bar.
- Screenshot at `8 / 5` aspect ratio.

**List row**
- Two lines: title in primary, description in tertiary. Same size.
- Hover fill `--background-tertiary`, radius `8px`.
- With JS, one shared pill slides between rows instead of each row fading.

**Section header**
- A 14px weight-500 label. Optional right-aligned tertiary link.

**Card** (one per page, at the end)
- Radius `16px`, padding `16px`, `--shadow-raised`, no border.
- Footer split by `1px dashed --border-strong`.
- Button: height `32px`, radius `8px`, padding `0 12px`, weight 500.

**Focus ring**
- `outline: 4px solid` text colour at 8 %, plus `box-shadow: 0 0 0 1px` at 30 %, radius `4px`.

## 7. Voice

- First person. Short sentences. No adjectives about self.
- Bio is prose, not a bullet list. Employers are inline links.
- Every list item is "Name" plus one plain sentence under about 12 words.
- No emoji. No CTA buttons. No dates. No tags.

## 8. Radius scale

`3.5px` marks · `4px` focus · `8px` rows and buttons · `10px` popover · `16px` card · `999px` pills.

## 9. To make it yours, not a copy

- Keep the system: one size, grey ramp, 640px column, inline marks.
- Change the accent colour and the one playful component. The font is free to reuse.
- Write your own copy. Do not reuse his text, logos, or mascot art.

---

# Inner pages

## 10. Page shell

- Every inner page reuses the home header: name (500) and role (tertiary). It is the only navigation, and it links home.
- There is no nav bar, no breadcrumb, no footer, and no "next article" link.
- `/work` renders the home page. `/library` has no index. The home page is the only index.
- The 404 page is a small tilted paper sheet (`rotate: -4deg`) that drops in over `.3s`.

## 11. Article header

- Left: title (14px, 500) over date (tertiary, `11 March 2025` format).
- Right: three `28px` icon buttons with `15px` icons, radius `6px`, gap `2px`. They are: view source, copy link, GitHub.
- Icon buttons are tertiary. Hover gives primary colour and a `--background-tertiary` fill.
- Copy feedback swaps the icon in place: old icon to `opacity 0; scale .6`, new icon in, with `--ease-snappy`.
- Tooltip: `13px / 18px`, padding `3px 8px`, radius `6px`, `--shadow-raised`, enters from `scale .96` in `.1s`.

## 12. Article typography

Still one size. Everything is `14px / 24px`.

| Element | Rule |
|---|---|
| Body | weight 450, colour `--text-secondary` |
| `h2` | weight 500, followed by a `1px` hairline that fills the row (`::after`, `flex: 1`, gap `16px`) |
| `h3` | weight 500, no rule |
| Paragraph → paragraph | `14px` |
| Heading → paragraph | `12px` |
| Before `h2` | `40px` |
| Before `h3` | `28px` |
| Before and after a demo or video | `40px` |
| Lists | gap `6px`, indent `16px`, a `4px` grey dot at `top: 10px` |
| Ordered lists | number in `--text-quaternary`, no dot |
| Blockquote | `2px` left border, `16px` indent, tertiary text |
| `hr` | `1px` `--border-primary`, margin `24px 0` |
| Table | hairline row borders, header `13px` tertiary, first column `32%`, tabular numerals |
| Footnote marker | `10px`, weight 500, tertiary |
| Footnotes block | `64px` above, a hairline, tertiary text at `20px` line height |
| Caption | `12px / 18px`, tertiary, centred, padding `12px 32px 24px` |

- Paragraphs are **justified by script**. Each line is measured and locked (`p.justified > .lock > .line`). Ligatures are turned off for it.
- The smallest text on the site is `10px` (footnote markers). The largest is `16px`, inside one demo.

## 13. Code

- Inline code: Roboto Mono `12px`, `--background-secondary`, `1px` border, radius `6px`, padding `1px 5px`, `nowrap`.
- Code block: `12px / 18px`, padding `12px`, Shiki with separate light and dark colour variables.
- The block is a tray inside a tray. Outer: text colour at 3 % alpha, radius `12px`, padding `0 4px 4px`. Inner `pre`: page background, radius `8px`, soft shadow.
- The tray header is `36px` tall. It holds a file icon, a `12px` weight-500 quaternary title, and a `28px` copy button.
- Tabs in a tray: height `28px`, radius `8px`. The active tab gets the page background and a small shadow.
- Command line (`/skills`): height `44px`, radius `12px`, `--background-secondary`, a quaternary `$` sigil, and `32px` raised action buttons.

## 14. Demos and figures

This is where the site spends its effort. The prose stays quiet so the demos can be rich.

- **Demo frame**: full column width, min-height `384px`, radius `10px`, page background. The edge is `box-shadow: 0 0 0 1px --border-primary`, not a border.
- **Canvas texture**: dot grid, `radial-gradient(circle, --border-secondary 1px, transparent 1px)` at `16px 16px`.
- **Controls under a demo**: `40px` tall, radius `10px`, `--gray-2`, `13px` text, gap `8px`.
- **Segmented control**: track `--gray-3`, radius `10px`, padding `3px`. Options are `28px` tall with radius `7px`. A shared white pill with `--shadow-raised` slides between them.
- **Figures**: auto-numbered with a CSS counter (`"Figure " counter(figure)`). The label is tertiary and the title is primary. Hairlines sit above and below. The caption is centred beneath.
- **Diagrams**: thin line art. Strokes are `.5px` to `1.25px`. Dashes are `2 3`. One accent, `--blue: #41a4ff`, used at 22 % fill.
- **Video**: `16 / 9`, radius `12px`, hairline ring, custom player.
- **Image zoom**: `3 / 2`, radius `8px`, `cursor: zoom-in`.
- **Nesting rule**: radii shrink by the padding as you go inward. Examples: `12 → 8`, `10 → 7`, `28 → 14`.
- **Colour rule**: demos may use any colour, P3 gamut included. The page around them never does.
- **Dark mode**: raised surfaces step up the ramp (`gray-1 → gray-3`, hover `gray-3 → gray-5`) because shadows read weakly on black.

## 15. Content pattern

- Essays are short. Paragraphs run 2 to 3 lines. Headings are 2 to 4 words.
- Work pages follow one arc: why I rebuilt it, the live demo, how I looked at it, anatomy, findings.
- The demo comes before the explanation. It appears within the first screen.
- Claims carry numbered footnotes with sources.
- Titles are plain nouns. Descriptions are one sentence.
- The `/skills` page pairs each rule with a before and after toggle.
