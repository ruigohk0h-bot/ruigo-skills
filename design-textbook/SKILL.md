---
name: design-textbook
description: UI/UX design foundations textbook (CRAP, Gestalt, spacing, typography incl. Japanese, color/WCAG, mobile thumb zones, dashboards, infographics) plus a pre-ship audit. Read before building or polishing any Space, widget, web UI or infographic.
---

# Design textbook

The full textbook lives in [TEXTBOOK.md](TEXTBOOK.md) (researched 2026-12-04 from Williams, NN/g, WCAG/MDN, Material, Apple HIG, Tufte). Read the relevant sections before designing; run the §10 audit before shipping. This skill is the foundation layer: `better-ui` holds surface/icon polish values and `better-motion` holds animation values — apply all three, in that order (foundations → polish → motion).

## Numbers to hold without looking up

- Contrast: normal text ≥4.5:1 (AA), large text ≥3:1, UI/icons/chart lines ≥3:1. #767676 on white is the lightest AA gray. Never carry meaning by color alone.
- Spacing: only the 4/8 scale (4, 8, 12, 16, 24, 32, 48, 64). Arbitrary values (13/19/27px) are wrong until justified. Within-group gap ≤ half the between-group gap.
- Type: one family, ~6 steps from one ratio (1.2 dense UI / 1.25 general), ≤3 size levels per section, weights 400/500/600–700 only. Body 16px, line-height ~1.5.
- Japanese: body line-height 1.7–2.0, letter-spacing 0.04–0.1em, min body 16px / caption 12px, `line-break: strict`, `lang="ja"`, no faux bold/italic (`font-synthesis: none`, load real weights), Latin font first in the stack.
- Data: `tabular-nums` everywhere numbers appear; numeric columns right-aligned; bars start at zero; label charts directly, no distant legends.
- Touch: hit areas 44–48px, ≥8px apart; primary actions in the mobile thumb zone (bottom third); bottom nav 3–5 items with icon + label.
- Dark mode: base #121212 not #000, higher surface = lighter, desaturate accents, re-test contrast per surface.
- Palette: neutrals (~90%) + one accent + reserved semantic colors. No rainbow cards, no decorative gradients.

## Working rules

- One winner per screen/section: exactly one element wins (position > size > weight > color > space, combined). Squint test before shipping.
- Grouping is pre-attentive: proximity and common region do the grouping; whitespace first, cards only when whitespace fails, never card-in-card.
- Every number on a dashboard needs a comparison (vs period / target / benchmark); color follows goodness, arrows follow direction.
- Design loading, empty, stale and error states for every data surface, not just the happy state.
- Infographics: one sentence message as the title, 5–7 blocks of one idea each, single-column reading order, thumbnail test.

## Pre-ship audit (30 seconds)

Squint test passed / one primary action / all spacing on the 4/8 scale / all text ≥4.5:1 / numbers tabular + right-aligned / targets ≥44px / no color-only meaning / no element that can't be justified in one sentence. Full 26-row flaw→fix table: TEXTBOOK.md §10.
