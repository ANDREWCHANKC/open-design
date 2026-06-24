# MCTRL Dashboard Redesign — Design System

Pastel-glass redesign of the MCTRL crypto-mining hub (`MCTRL/hub/static-vue/src` in the mounted folder).
When building a new page, read the relevant Vue component(s) for structure/data, then style with the standard below.
All output is Design Components (`.dc.html`), inline styles only.

## Palette
- **Page background**: soft pastel gradient wash (lavender → mint → peach), very light. Cards float on top.
- **Glass card**: `background:rgba(255,255,255,0.55)`, `border:1px solid rgba(255,255,255,0.9)`,
  `backdrop-filter:blur(20px) saturate(140%)`, `box-shadow:0 18px 44px -22px rgba(60,50,120,0.34),inset 0 1px 0 rgba(255,255,255,0.95)`, `border-radius:22px`.
- **Ink (text)**: primary `#211f47`; secondary `rgba(33,31,71,0.6)`; muted `rgba(33,31,71,0.45)`; faint `rgba(33,31,71,0.42)`.
- **Accents**: indigo `#6366f1`→`#7c8cf8` (primary buttons / actions), violet `#7c3aed` (fees), green `#15a06b` (positive / revenue), rose `#e11d48` (negative).
- **Status**: online/up = green `#15a06b`; warning = amber `#f59e0b`; error/down = rose `#e11d48`.
- **Coin badges**: BTC `#f7931a`, DOGE/LTC `#c2a633`.
- Keep to 1–2 background tints max. Don't invent new hues — derive with oklch from the above if needed.

## Type
- **Sans**: 'Plus Jakarta Sans' — all UI text.
- **Mono**: 'JetBrains Mono' — numbers, units, tickers, hashes, labels in caps.
- **Section header (h3)**: 13px, 800 weight, uppercase, `letter-spacing:0.05em`, color `#211f47`.
- **Big stat**: 30–32px, 800, `letter-spacing:-0.01em`, line-height ~1.1.
- **Unit suffix**: 11–12px mono, muted.
- **Body**: 13px, line-height ~1.5.

## Components / conventions
- **Glass card** — the recipe above. Hover lift (optional): `transform:translateY(-5px)` + deepened shadow.
- **Primary button**: indigo gradient, white text, 700, `border-radius:9–11px`, `box-shadow:0 8px 18px -8px rgba(99,102,241,0.65)`.
- **Secondary/ghost button**: `background:rgba(255,255,255,0.6)`, `border:1px solid rgba(255,255,255,0.85)`, ink-secondary text.
- **Input**: `background:rgba(255,255,255,0.7)`, soft white border, `border-radius:8–11px`, no outline.
- **Divider**: `height:1px;background:rgba(33,31,71,0.08)`.
- **Layout**: card grids use `gap:16px`; card inner stacks use flex/grid + `gap`. Radius 22px on cards, 8–11px on controls.
- **Spacing**: card padding ~18px 20px.

## Source mapping (live → redesign)
- `FarmStatusPanel.vue` → `MCTRL Homepage - Soft Pastel Glass.dc.html`
- Always re-check the live Vue file before editing — structure changes upstream; match it.

## Workflow
- One page = one `.dc.html`. New page → new file (and ideally a fresh session for speed).
- Read live Vue for structure + data shape; restyle to this system. Don't reference the repo's CSS.

## Provenance

Formalized by Open Design from candidate f941bc36-c478-43ad-83ca-6a2c1a541b6b.
