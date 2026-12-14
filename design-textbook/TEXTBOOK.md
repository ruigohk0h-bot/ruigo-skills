# UI/UX教科書（Muse常時参照）

_Built 2026-12-04 by deep research at the user's direction, following the method in りる@wow_runa's post (teach Muse design via a textbook). Sources are cited inline (§Sources). Apply together with the better-ui / better-motion skills: they hold polish and motion values; this book holds the foundations. The user's own document rules (dark black text, medium-to-bold, Meiryo-first) outrank this book where they conflict._

# UI/UX and Visual Design Foundations — Practical Textbook for an AI Agent Building Web UI

> Scope: personal dashboards, data trackers, small web apps, in-chat widgets, infographics.
> How to use: apply §1–§9 when building; run §10 as a pre-ship audit on every screen. Rules are stated as checkable defaults — deviate only deliberately, for a named reason.
> Evidence key: **[verified live]** = primary page opened and read in the research browser on 2026-12-04. **[index]** = search-index read on 2026-12-04, corroborated across ≥2 sources where a number matters.

## Summary

Professional UI is not decoration. It is, in order: **(1) grouping the user can parse pre-attentively** (proximity / Gestalt), **(2) one obvious hierarchy** (contrast, size, position), **(3) a tiny repeated system** (one spacing scale, one type scale, neutrals + one accent), and **(4) restraint** — every extra element competes with the important ones (Nielsen heuristic #8; Tufte's data-ink ratio). Most AI-generated UI fails on the same dozen faults: timid contrast, centered/equal everything, arbitrary spacing, too many colors/sizes/cards, color-only meaning, truncated axes, and filling all available space. §10 is the fix list.

The load-bearing numbers to memorize:

| Domain | Numbers |
|---|---|
| Contrast (WCAG) | Normal text **≥4.5:1 AA, ≥7:1 AAA**; large text **≥3:1 AA, ≥4.5:1 AAA**; UI components/icons/chart lines **≥3:1** |
| Touch targets | **44×44pt Apple / 48×48dp Material**; WCAG 2.2 floor 24×24px (AA) — ship 44–48px; **≥8px** between targets |
| Spacing | Base **4px**, layout rhythm **8px**: scale 4, 8, 12, 16, 24, 32, 48, 64 |
| Type | Body **16px** (Japanese 16px min), line-height **~1.5** body / **~1.2** display; Japanese body **1.7–2.0**; line length **45–75 characters, ~66 ideal** |
| Type scale | One ratio, **1.2 (dense UI) to 1.25 (general)**; ≤3 size levels per section |
| Bottom nav | **3–5 items**, icon + label, bar ~56–64px + safe-area inset |
| Tables | Numbers **right-aligned + tabular figures**; row height **40–52px** default |
| Dark mode | Base **#121212** (not #000), higher surface = **lighter**, desaturate accents |

---

## 1. The Four Classic Principles — CRAP (Robin Williams)

Source: Robin Williams, *The Non-Designer's Design Book* (1994; 4th ed. 2014), summarized by UW–Madison DesignLab [index] https://designlab.wisc.edu/resources/design-tips-and-tricks/crap-principles/ and TCU Center for Digital Expression, quoting Williams directly [index] https://cdex.tcu.edu/resources/tech/document-design/

### 1.1 Contrast — "If elements are not the same, make them very different"
- **Rule:** The most important element must differ *decisively* — in size, weight, color, or space — not by a timid step. Williams (via TCU): avoid elements that are "merely similar."
- **UI application:** Exactly **one primary button** per view (solid accent); secondary = outline/ghost, tertiary = text only. Page title decisively larger/heavier than section titles, which are decisively larger than body. KPI value decisively larger than its label.
- **Test:** Squint / blur test — at a blur, the primary action and main value must be the obvious surviving blobs (see §4).
- **Beginner/AI mistakes:** 12px vs 14px headings; regular vs semibold as the *only* hierarchy; five buttons all solid in different colors; gray text on light-gray "for elegance" (fails §6 contrast). Timid differences read as *mistakes*, not hierarchy.

### 1.2 Repetition — "Repeat some aspect of the design throughout the entire piece"
- **Rule:** Same kind of thing = same visual treatment, everywhere. Repeat color, shape, radius, spacing, type style, icon style.
- **UI application:** Define tokens once: one button height/radius, one card padding, one input style, one icon set/stroke width, one link style. A user who learns one screen has learned all screens (also Jakob's Law — users expect your UI to work like the ones they already know).
- **Beginner/AI mistakes:** Each card/widget invented fresh — different radii, shadows, heading sizes, button styles on one page; mixing filled and outline icons; a new accent color per section. Inconsistency forces re-learning on every screen and reads as "AI slop" instantly.

### 1.3 Alignment — "Nothing should be placed arbitrarily; every element has a visual connection to another"
- **Rule:** Every edge lines up with something. Prefer **one strong alignment per layout** — left alignment for text in LTR languages (it gives the eye a rail); centered text only for short display lines, never for body copy, form labels, or table text.
- **UI application:** Snap to the grid (§3); share a left edge for title, body, and actions in a card; align form labels and fields on one column; align table columns strictly (§8). Deliberate misalignment is allowed only as a single, obvious focal break — never as drift.
- **Beginner/AI mistakes:** Center-everything layouts; elements off by 3–7px ("eyeballed"); mixed left/center alignment in one card; optical misalignment ignored (e.g., an icon or a play triangle that is mathematically centered but looks off — nudge optically).

### 1.4 Proximity — "Items related to each other should be grouped close together"
- **Rule:** Distance *is* meaning. Gap **inside** a group must be visibly smaller than gap **between** groups — use **at least a 2× ratio** (e.g., 8px within, 16–24px between).
- **UI application:** Label tight to its input (not equidistant between two fields); heading tight to the paragraph/chart it heads, with larger space *above* it than below it; actions tight to the object they act on; KPI label/value/delta as one tight cluster.
- **Beginner/AI mistakes:** Uniform spacing everywhere (nothing groups, everything floats); label halfway between two fields (ambiguous ownership); heading with equal space above and below, so it belongs to neither section; a "Delete" button closer to the neighboring item than to its own.

---

## 2. Gestalt Principles for UI

Origin: Wertheimer/Köhler/Koffka (1920s); figure/ground from Rubin; **common region** added by Palmer (1992). NN/g treatment summarized [index] https://typenorm.com/articles/gestalt-principles-in-ui-design

Perception is pre-attentive: users group the screen *before* reading a word. If grouping cues conflict, confusion comes first and cannot be fixed by copy.

| Principle | Rule for UI | Practical guidance |
|---|---|---|
| **Similarity** | Same color/shape/size/weight = same kind of thing | All links one style; all primary actions one style; all destructive actions one (distinct, dangerous) style. Never style a non-link like a link (blue + underline), never style Delete like a normal button. Inconsistent styling of equivalent elements breaks the category. |
| **Common region** | Things inside one boundary = one group — **stronger than proximity** (Palmer: two dots in one box group together even if a dot outside is closer) | Use a card/panel/shared background when a group is heterogeneous (image + title + rating + button) or proximity alone is ambiguous. Corollary: **do not card everything** — if every group is boxed, the box stops meaning anything, and nested cards-in-cards destroy it. Prefer whitespace first; add a region only when whitespace fails. |
| **Continuity** | The eye follows lines, edges, and aligned sequences | Align columns/rows so the eye has a path; keep timelines, steppers, and reading flow on one axis; don't interrupt a column with a stray offset element. A broken edge reads as an error. |
| **Closure** | The mind completes incomplete shapes | Partially visible next card/slide at a carousel or scroll edge correctly signals "more →". Outline icons rely on closure — so icon-only buttons must be conventional or labeled; never assume an abstract icon is understood. |
| **Figure/ground** | One thing is the figure; everything else must recede as ground | Modals/dialogs: dim/scrim the ground. Primary content must separate from background by contrast/luminance, not just a faint border. Avoid ambiguous overlaps, busy image backgrounds under text, and low-contrast "ghost" cards that are neither figure nor ground. |
| **Common fate** (bonus) | Things that move/change together = one group | Animate linked elements together (chart + its legend highlight); never animate unrelated elements simultaneously. |

**Conflict rule:** when principles disagree, the screen is buggy — e.g., two items close together (proximity says "group") but styled differently (similarity says "different") will be misread. Audit for conflicts, not just for each principle alone.

---

## 3. Whitespace, Layout, Spacing & Cognitive Load

### 3.1 Spacing system — never invent a spacing value
- **Base unit 4px; layout rhythm 8px.** Material: "All components align to an 8dp square baseline grid… Iconography… align to a 4dp square baseline grid. Type aligns to a 4dp baseline grid"; mobile screen-edge margins 16dp [index] https://m1.material.io/layout/metrics-keylines.html
- **Scale (only these values):** `4, 8, 12, 16, 24, 32, 48, 64` (+ 96 for page-section gaps). Inside components use the 4-steps (4/8/12/16); between components/sections use the 8-steps (16/24/32/48/64).
- **Defaults that work:** card padding 16px (24px for a hero card); gap between sibling cards 16–24px; section gap 32–48px; icon-to-label gap 8px; label-to-field gap 4–8px.
- **Why a discrete scale:** it makes grouping ratios (§1.4) automatic, renders on whole pixels at common densities, and removes ~90% of spacing decisions.
- **AI mistake:** arbitrary values (13px, 19px, 27px) — the fingerprint of generated UI. If a value is not on the scale, it is wrong until justified.

### 3.2 Whitespace and density
- Whitespace is **structure, not emptiness**: it is what makes grouping (§2), hierarchy (§4), and line-tracking possible. Removing it to "fit more" removes the structure that makes the content usable [index] https://blakecrosley.com/blog/nothing-is-structural
- **"Filling the screen" hurts comprehension** for three compounding reasons: (1) no whitespace → no proximity signal → user must read everything to find anything; (2) every extra element competes with the relevant ones and raises extraneous cognitive load (Nielsen heuristic #8, §8); (3) scanning (§4) collapses — with no headings/space landmarks, users fall back to the inefficient F-pattern and miss most content.
- **Density trade-off, honestly:** density is legitimate for *expert, repeated, comparison* tasks (trading terminals, dense tables §8) where users know where things are. It is a tax for *novice, occasional, reading* tasks. Rule: **default comfortable; offer compact as a user choice in data tools; never default to compact for a general audience.** In-chat widgets and dashboards for a personal user default comfortable.
- **Margins:** never let content touch the viewport edge — 16px minimum on mobile, 24px+ on desktop; cap reading measure (§3.3) instead of stretching to fill wide screens.

### 3.3 Line length
- **45–75 characters per line; ~66 ideal** — Bringhurst, *The Elements of Typographic Style*; Apple HIG gives 50–75 [index] https://design.verdigris.co/foundations/typography.html ; in CSS: `max-width: 65ch` for prose. Beyond ~80, the eye loses the next line on the return sweep; below ~40, reading becomes choppy. Tables/dashboards are *scanning* surfaces and are exempt — prose is not.

### 3.4 Cognitive-load laws → UI rules
Sources: Laws of UX summaries corroborated [index] https://github.com/ryanthedev/design-for-ai/blob/HEAD/skills/usability/references/usability-principles.md

| Law | Statement | UI rules |
|---|---|---|
| **Miller (1956), revised by Cowan (~2001)** | Working memory ≈ **7±2 chunks** in Miller's original tasks; **~4±1 for novel information** (Cowan). **Not** a cap on visible menu items — a cap on what users must *hold in memory* | Chunk: group long forms/lists into labeled sections of ~3–5; use steppers/wizards when the user must remember earlier answers; prefer **recognition over recall** (show options, recent items, defaults) instead of asking users to remember codes/IDs/previous screens. Do **not** use "7±2" to justify cutting a visible nav to 7 items. |
| **Hick–Hyman (1952)** | Decision time grows with **log₂(n+1)** — with the number *and complexity* of choices | Few, clear choices at decision points; progressive disclosure (show the 3–5 options that serve most tasks, the rest one labeled level down); categorize long option sets; break complex tasks into steps. Do not present 12 equal actions on a card. |
| **Fitts (1954)** | Time to hit a target = f(distance, size): `MT = a + b·log₂(2D/W)` | Primary actions **big and close**: near the content they act on, at screen edges/corners on desktop, in the thumb zone on mobile (§7); destructive/far-away placement for dangerous actions is a *feature* (distance = safety). Minimum sizes in §7. |
| **Cognitive Load Theory (Sweller)** | Load = intrinsic (task) + extraneous (design) + germane (learning) | Your job is only to cut **extraneous** load: remove decoration, redundancy, split attention (put labels *at* the chart, not in a distant legend), and inconsistent patterns. Manage intrinsic load by decomposition, not by dumbing down. |

---

## 4. Visual Hierarchy & Scanning

- **Hierarchy levers, strongest first:** (1) **position** (top / top-left in LTR is seen first), (2) **size**, (3) **weight**, (4) **color/contrast**, (5) **space around it** (isolated elements attract), (6) shape/motion. Use levers *in combination* for the #1 element; use one mild lever for secondary distinctions.
- **One winner rule:** each screen/section has exactly **one** element that wins. If two elements shout, neither is heard. NN/g guidance summarized: **no more than 3 size levels per layout section** (small / medium / large) [index] https://github.com/bihanikeshav/fixmyslop/blob/HEAD/docs/design-research/visual-hierarchy.md
- **Tests:** (a) *Squint/blur test* — blur to illegibility; the primary value/CTA must still dominate. (b) *5-second test* — a viewer can state the screen's purpose and main number after 5s. (c) *Order test* — you can name, in order, the first 3 things seen; if that order isn't the intended order, redesign.

### Scanning patterns (NN/g eyetracking, Nielsen 2006; Pernice 2017/2019)
Summarized [index] https://attck.com/blog/how-users-see-scan-and-ignore/
- **Users scan, not read:** in NN/g's early study 79% of users scanned every new page; only a minority read word-by-word. Design for scanning first.
- **F-pattern** — what happens on dense, *unstructured* text pages: two horizontal sweeps at the top, then down the left edge; most of the rest is missed. **It is a symptom of weak structure, not a template to copy.** Implications: front-load headings and first words of lines with the key terms; never bury the key point at the end of a paragraph or the right side of a dense page.
- **Layer-cake pattern** — the *desirable* pattern on well-structured pages: eyes fixate on headings/subheadings and dip into body only when a heading promises relevance. Earn it with real, informative headings (not "Overview" / "Details").
- **Z-pattern** — a layout heuristic for *sparse, single-goal* pages (hero, landing, simple widget): top-left → top-right → diagonal → bottom-right. Put identity top-left, secondary action top-right, primary CTA at the terminal bottom-right. Note honestly: Z is a print/Gutenberg-derived heuristic, not one of NN/g's eyetracking-documented patterns — use it for sparse pages only.
- **Spotted pattern** — targeted search: users jump to distinctive items (numbers, links, bold terms, names). Make the things users search *for* visually distinctive — and don't bold so much that nothing is distinctive.

---

## 5. Typography for Screens

### 5.1 System
- **One family for UI** (two max: one display + one text, or sans + mono for data). One **type scale** from one ratio: **1.2** for dense product UI, **1.25** for general/editorial. Base 16px × 1.25 → 16, 20, 25, 31, 39…; round to clean values and pair each with a line-height [index] https://lucky.graphics/learn/typography-scale-system-guide/
- **Material 3 reference scale** [verified live] https://m3.material.io/styles/typography/applying-type — five roles (display / headline / title / body / label) × three sizes; e.g. bodyLarge 16/24, bodyMedium 14/20, displayLarge 57/64. You don't need 15 styles for a small app: **ship ~6** — display/h1, h2, h3/title, body, small, caption/label.
- **Limit weights:** 400 (body), 500 (labels/emphasis), 600 or 700 (headings). Load only the weights you use (see faux bold, §5.3).

### 5.2 Numbers that hold
| Setting | Rule |
|---|---|
| Body size | **16px** default web; never below 14px for sustained reading; captions floor 12px (Latin) |
| Line height | Body/label **~1.5**; title/headline/display **~1.2** — Material 3 [verified live, same URL as above]: "for larger type… 1.2 times… for smaller body copy… around 1.5 times." Headings 1.1–1.3, small text may need 1.4–1.6 in absolute terms |
| Letter spacing | Body: **0** (never track out lowercase body text). Headings large: slightly negative (−0.01 to −0.02em). All-caps labels: **+0.05 to +0.1em** and small size — caps without tracking is cramped |
| Alignment | Left-align body (LTR); never justify web body text (creates rivers); never center multi-line text |
| Case | Sentence case for headings/labels/buttons. ALL-CAPS only for tiny overline labels. Title Case On Every Word is noise |
| Emphasis | Weight first, then size, then color. Italic for true italics contexts only (titles, terms) — not as a general emphasis hammer |

### 5.3 Japanese text (日本語)
Sources [index] https://www.typingmind.com/skills/reason-machines-awesome-design-md-jp ; https://raginibuilds.com/explainers/cjk-typography ; https://css.dev/properties/font-synthesis
- **Line height 1.7–2.0 for body** (common working value **1.8**), vs 1.4–1.5 for Latin — CJK glyphs fill the full em box and need the air. Headings may tighten to ~1.4–1.5.
- **Letter spacing:** `0.04em–0.1em` on body Japanese is normal and improves readability (opposite of Latin body practice); headings ~0.
- **Minimum size:** body **16px** (Latin floor is lower); captions **12px** — dense kanji strokes become illegible smaller.
- **No faux anything:** Japanese has **no italic tradition** — never italicize/slant Japanese; browsers synthesize an ugly oblique. Set `font-synthesis: none` (or at least `font-synthesis-style: none; font-synthesis-weight: none`) for Japanese and **load real weights**: many Japanese webfonts ship limited weights (e.g. Noto Sans JP 400/500/700); asking for 600 when it isn't loaded smears glyphs into faux bold, filling counters in dense kanji. Emphasis instead: real bold weight, color, size, or 「brackets」/圏点 (emphasis dots) where culturally apt.
- **Line breaking:** set `lang="ja"` (enables correct breaking, fonts, screen readers); `line-break: strict` for kinsoku shori (禁則処理 — closing punctuation 。、」』 etc. must not start a line); `word-break: normal`; use `word-break: auto-phrase` / `<wbr>` on headings where available so lines break at phrase boundaries, not mid-phrase. Full-width punctuation carries built-in space — `text-spacing-trim` trims doubled gaps where supported.
- **Font stack:** Latin font *first*, Japanese font after (Latin glyphs in Japanese fonts are less refined): e.g. `Inter, "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Yu Gothic", sans-serif`. Use `palt` (proportional kana) only for short headings/labels, never body.
- **Mixed text:** numbers/Latin inside Japanese benefit from a small space (text-autospace where supported); keep units attached to numbers.

### 5.4 Tabular numbers for data
- **Always** `font-variant-numeric: tabular-nums` in tables, KPI cards, timers, counters, and any column of figures. Material 3 [verified live, typography URL above]: "Use tabular figures… rather than proportional digits in tables or places where values may change often, such as clocks… to keep values optically aligned" and prevent layout shift when values change.
- Right-align numeric columns (§8) only works if digits are tabular — proportional digits + right alignment still ragged.

---

## 6. Color

### 6.1 Build a small palette — neutrals + one accent
- **Structure:** a neutral ramp (≈6–8 steps: background, surface, border, muted text, body text, strong text) + **one accent hue** (primary actions/links/focus) + **reserved semantic hues** (success / warning / danger / info) used *only* for those meanings. That is the whole palette for a small app.
- Neutrals do ~90% of the work; the accent means something *because* it is rare. A second brand accent is permissible only with a defined, different job.
- Slightly tint neutrals toward the accent hue (warm or cool consistently) — pure #808080-family grays next to a colored accent look dirty/discordant. Never mix warm and cool grays in one UI.
- **AI mistakes:** rainbow KPI cards; a new hue per chart/widget; purple-blue gradients on everything (gradient = decoration pretending to be hierarchy); accent used for decoration, so it no longer signals "interactive/important"; semantic colors reused decoratively (a red "Sale" badge trains users to ignore real errors).

### 6.2 Contrast — WCAG numbers (non-negotiable)
MDN/WCAG [verified live] https://developer.mozilla.org/en-US/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable/Color_contrast

| Content | AA (ship floor) | AAA (aim for body text) |
|---|---|---|
| Normal text | **4.5:1** (SC 1.4.3) | **7:1** (SC 1.4.6) |
| Large text (≥18pt/24px, or ≥14pt/~18.7px bold) | **3:1** | **4.5:1** |
| UI components, icons, focus indicators, chart lines/boundaries (SC 1.4.11) | **3:1** vs adjacent colors | — |

- Reference point: **#767676 on white = 4.54:1** — the lightest gray that passes AA for normal text on white. Any "subtle" gray lighter than that is decoration, not text. Placeholder text and disabled-looking-but-active text are the usual failures.
- Ratios are not rounded: 4.49:1 fails.
- **Never color alone (WCAG 1.4.1, Level A):** any information carried by color must also be carried by text, icon, shape, pattern, or position — red/green status needs ▲▼ / +− / labels; ~8% of men have color-vision deficiency. See §8.

### 6.3 Color-meaning pitfalls
- **Red/green** is the most fragile pair (common CVD) and culturally loaded (danger/loss vs go/gain) — in finance, note the convention **inverts in some East Asian markets (red = up, green = down in Japan/China)**; always pair with sign/arrow so locale can't flip the meaning.
- **Cultural/contextual meanings are not universal:** white, purple, yellow etc. carry different mourning/celebration connotations across cultures — don't encode critical meaning in culturally-variable hues.
- Saturated colors side-by-side vibrate and cheapen; large saturated *areas* overwhelm — saturation is for small, important things.
- Blue reads as "link/interactive" by convention — don't use the link blue for non-interactive text.

### 6.4 Dark mode specifics
Material Dark Theme [verified live] https://m2.material.io/design/color/dark-theme.html
- **Base surface #121212 (dark gray), not pure black #000000** — black kills elevation/shadows and maximizes eye strain. (Deliberate exception: OLED power-saving/video contexts; Apple system backgrounds do use true black — know it's a trade-off, not a default.)
- **Elevation = lighter, not shadow:** higher surface gets a white overlay — Material: 0% at 0dp → 5% at 1dp → 12% at 8dp → 16% at 24dp. Cards lighter than background; modals lighter than cards.
- **Contrast target:** dark surface vs 100% white text ≥ **15.8:1**, so text still passes 4.5:1 on the *lightest* elevated surface.
- **Desaturate and lighten accents:** use the light tonal range (≈200 tone) of the palette; saturated colors on dark "vibrate" and fail contrast. Text: white at ~87% (high emphasis) / ~60% (medium) rather than pure #FFF everywhere.
- Dark mode is a **second designed theme** (own tokens), not a CSS filter/inversion. Test charts, borders (use white ~8–12% borders), and images in it separately.

---

## 7. Mobile-First UI

### 7.1 Thumb zones & reachability
Steven Hoober's field research (1,333 observations): **49% of users hold one-handed; ~75% of touches are by thumb** [index] https://ramoslabs-ds.edwardramosp.workers.dev/patterns/mobile-first/
- **Bottom ~third = natural zone:** primary navigation, primary CTA, frequent actions live here.
- **Middle = stretch zone:** content and secondary actions.
- **Top = hard zone (requires regrip):** branding, title, rare actions only. Never put the primary CTA, close/confirm of a frequent flow, or a hamburger containing primary navigation *only* at the top on a large phone (modern phones 6.1–6.9″).
- Desktop patterns relocate downward on mobile: modal → **bottom sheet**; sidebar → **bottom nav**; top toolbar → **bottom/sticky action bar**; hover does not exist — nothing essential may be hover-only.
- Respect the **safe area**: nothing tappable in the bottom ~20px gesture zone; add `env(safe-area-inset-bottom)` padding.

### 7.2 Tap targets
Corroborated summary [index] https://www.cssmates.com/touch-friendly-button-sizes-the-minimum-tap-target-dimensions-for-mobile-web-design/ ; Material layout [index] https://m1.material.io/layout/metrics-keylines.html ("touch targets should be at least 48×48dp… 8dp or more space between them")
| Source | Minimum |
|---|---|
| Apple HIG | **44×44pt** |
| Material Design | **48×48dp** |
| WCAG 2.2 AA (2.5.8) | 24×24 CSS px (legal floor, with spacing exceptions) |
| WCAG AAA (2.5.5) | 44×44 CSS px |

**Ship rule: 48×48px hit area for primary mobile targets (44px absolute floor), ≥8px gap between adjacent targets.** The *visible* icon may be 24px — pad the hit area to 48px. Desktop pointer targets may be smaller (24px+) but keeping 32–40px costs nothing. Fitts (§3.4): bigger + closer = faster + fewer errors.

### 7.3 Bottom navigation
- **3–5 destinations** (Material/Apple pattern); 4 is a comfortable default. More than 5 → targets shrink below §7.2 and labels truncate; fewer than 3 → don't use a bar.
- **Icon + text label always** — icon-only bars measurably hurt discoverability; labels also disambiguate abstract icons (closure, §2).
- Top-level destinations only, all at the same hierarchy level; active state unmistakable (fill/pill + label weight, not a subtle tint). Bar height ≈ **56–64px + safe-area inset**; content must pad so the bar never covers it.
- On desktop/wide, the same destinations move to a left rail/sidebar — same order, same labels (repetition, §1.2).

---

## 8. Data-Dense Screens & Dashboards

### 8.1 Chart choice — let the question pick the chart
Tufte-based decision table [index] https://github.com/kogakure/skills/blob/HEAD/infographics/tufte/SKILL.md ; encoding accuracy [index] https://software-engineering-guide.github.io/en/topics/05-10-data-visualization-design/
| Question | Use | Avoid |
|---|---|---|
| Trend over time (1–few series) | **Line chart**; label endpoints directly | Area-fill gradients, bars for continuous time |
| Compare magnitudes / ranking | **Bar chart, sorted**, horizontal if labels are long | Pie, 3D bars |
| Part-to-whole | Sorted bar / stacked bar showing shares; pie only for 2–3 slices where the split *is* the story | Pie/donut with 6+ slices |
| Exact values, few items (<~20), lookup task | **A table** — a chart is slower | Any chart |
| Distribution | Histogram (n≥50) / dot or strip plot (n<50) | Pie |
| Relationship between 2 variables | Scatterplot | Line (implies continuity that isn't there) |
| Many series over time | **Small multiples** (same scale/design, tiled) or sparkline table | One spaghetti chart |

- Position/length on a common scale is the most accurate encoding; angle/area/color-intensity are the least — that ordering is *why* bars beat pies.

### 8.2 Tufte — kill chartjunk, maximize data-ink
Edward Tufte, *The Visual Display of Quantitative Information* (1983): **"Above all else, show the data."**
- **Data-ink ratio:** maximize the share of ink that changes when the data changes. Erase, in order: 3D effects, shadows/glows on data, heavy gridlines (keep faint horizontal only, or none), chart borders/boxes, redundant legends, duplicated labels, decorative icons inside charts, background images/gradients.
- **Graphical integrity:** bar axes **start at zero** (truncated bar axes lie by length); lie factor ≈1 (visual effect size = data effect size); don't encode 1-D values as area/volume; label dual axes prominently or, better, don't use them.
- **Label directly** on the chart (series name at the line's end) instead of a legend that forces eye travel (split attention, §3.4). Put units in the axis/title once, not on every tick.
- **Small multiples & sparklines:** many small same-scale charts beat one complex chart; word-sized sparklines belong inside tables/KPI cards next to the number they explain.

### 8.3 Tables
Sources [index] https://brainy.ink/paper/data-table-design ; NN/g-derived checklist https://uxpickle.com/designing-tables-with-lots-of-data/
- **Alignment:** text **left**, numbers **right** (decimals/place values line up), headers aligned *with their column's data*; status/badges may center. Never center body data. Tabular figures (§5.4) mandatory.
- **Structure:** first column = human-readable identifier (a name, not an internal ID); columns ordered by importance, related columns adjacent; **sticky header row** (and sticky first column on wide tables) so context survives scrolling.
- **Lines:** light horizontal row dividers only; **no full grid, no vertical lines** (alignment + spacing already do the work). Zebra striping: optional, very subtle, only for wide/dense tables — borders + hover highlight usually suffice.
- **Row height:** Material data-table baseline 52dp, header 56dp; IBM Carbon offers 24/32/40/48/64px. **Default 40–48px** (52px if rows are tapped); compact 32–36px only for expert dense tools; offer density toggle in serious data tools and persist it.
- **Cells:** one line per cell by default — truncate with ellipsis + full value on hover/focus/detail; consistent number formatting (same decimals, thousand separators, units in header); empty = "—" or "None", never a mysterious blank; show the sorted column + direction visibly.

### 8.4 KPI cards & dashboard composition
Dashboard principles corroborated [index] https://www.hatypo.studio/insights/saas-dashboard-design-12-principles-for-data-heavy-products
- **Anatomy of a good KPI card:** small muted label → **one big number** (the card's only winner, §4) → **comparison** → optional sparkline. Nothing else.
- **Every number needs a comparison:** vs previous period, vs target, or vs benchmark — a bare "4.2%" is meaningless. Delta shows direction (▲▼), sign (+/−), period ("vs last month"), and whether up is *good* (for churn/cost, down is good — color must follow goodness, not direction).
- **Cap the overview:** ~**5–7 primary metrics** on an overview; everything else behind tabs/drill-down (progressive disclosure, Hick §3.4). Most important metric top-left, largest.
- **One card design, repeated** (§1.2): same padding, label style, number size, delta style across all cards. No rainbow cards — status color only when a threshold is actually crossed.
- Design **all states**: loading (skeleton in the card's shape), empty ("No data yet — connect X"), stale (timestamp "Updated 09:41"), and error. A dashboard that only designs the happy state is unfinished.
- Nielsen heuristic #8 as the dashboard law: an interface "should not contain information… irrelevant or rarely needed; every extra unit competes with the relevant units" [index] https://playfairdata.com/how-nielsens-usability-heuristics-apply-to-visual-analytics/

---

## 9. Infographic Design

Sources [index] https://www.sbtexmedia.com/blog/infographic-design-guide.html ; https://www.ff2d.com/infographic-design-layout-tips-for-non-designers-9-rules-to-organize-data-clearly/ ; Univ. of Denver guide https://libguides.du.edu/c.php?g=90705&p=11723115
- **One message, stated in one sentence, before designing.** If it can't be stated, it isn't ready. The title *is* that message ("Tickets fell 40% after the redesign"), not the topic ("Support Ticket Report"). Everything not supporting the sentence is cut.
- **Use an infographic only when the information has a shape** — comparison, process/sequence, proportion, change over time, hierarchy/relationship. No shape → a well-formatted list/table is the honest format.
- **Chunking:** one idea per block (heading + one visual + short explanation); **5–7 blocks** for a vertical infographic — more is a report, not an infographic. Group by meaning with proximity/common region (§2); each block must be consumable in one glance-pass.
- **Reading order is designed, not hoped for:** default **single-column, top-to-bottom** flow (removes the "what next?" decision); clear entry point (big title + 15–25-word intro); consistent direction throughout; **number the sections** whenever order matters; side-by-side only for genuine comparisons (before/after, A vs B); end with a conclusion/takeaway, not a trailing minor stat.
- **Density vs clarity:** headline ≥ **~3× body size** or hierarchy vanishes at thumbnail size; body line-height 1.4–1.6; cap the palette (working heuristic from practice guides: ~3 colors, one font pairing — treat as a discipline aid, not a law); every color/icon must carry meaning or be removed (Tufte §8.2 applies in full: no 3D, no truncated axes, no decorative chart types).
- **Thumbnail/squint test:** shrink to thumbnail and squint — if the hierarchy and main message don't survive, detail will not rescue it.
- Format follows channel: tall vertical for web/social scroll; landscape for slides/print. Don't design one and crop it into the other — the reading path changes.

---

## 10. Checklist — Common AI-Generated UI Flaws & Professional Fixes

Run top-to-bottom on every screen before shipping. Each row: **flaw → fix (section)**.

| # | Flaw (what AI output does) | Professional fix |
|---|---|---|
| 1 | Everything the same visual weight; nothing wins | One winner per screen/section; make it decisively bigger/heavier/more contrasted; demote everything else (§1.1, §4) |
| 2 | Timid contrast: 14 vs 16px, regular vs medium | Differences must be obvious at a glance — jump a full scale step + a weight step (§1.1, §5.1) |
| 3 | Center-everything; centered body text, labels, table text | Left-align text (LTR); center only short display lines (§1.3, §5.2) |
| 4 | Arbitrary spacing (13/19/27px), eyeballed alignment | Only 4/8-scale values; snap every edge to the grid (§3.1, §1.3) |
| 5 | Uniform gaps — labels float between fields, headings belong to nothing | Within-group gap ≤½ between-group gap; heading closer to what follows (§1.4) |
| 6 | Card-in-card-in-card; every group boxed with shadow | Whitespace first; one region level max; shadows only for true elevation (§2 common region) |
| 7 | Rainbow palette; new color per widget; gradient everything | Neutrals + 1 accent + reserved semantics; gradients removed unless they encode data (§6.1) |
| 8 | Light-gray "elegant" text; placeholders as labels | Text ≥4.5:1 (≥#767676 on white); real labels above fields, placeholders are examples only (§6.2) |
| 9 | Meaning by color alone (red/green dots, colored deltas) | Add icon + sign + text label to every color signal (§6.2, §8.4) |
| 10 | 6–10 font sizes/weights on one screen; multiple font families | One family, ~6 scale steps, ≤3 sizes per section, weights 400/500/600–700 only (§5.1, §4) |
| 11 | Tiny text (11–13px body), tight line-height to "fit more" | Body 16px, line-height ~1.5; Japanese 16px / 1.7–2.0 (§5.2–5.3) |
| 12 | Faux bold/italic Japanese; missing weights requested | Load real weights used; `font-synthesis: none` for JA; never italicize JA (§5.3) |
| 13 | Proportional digits in tables/KPIs; numbers left-aligned; values jump as they update | `tabular-nums` + right-align numbers + header aligned to match (§5.4, §8.3) |
| 14 | Filling the screen: no margins, edge-to-edge text, 15 widgets | Cap measure at ~65ch for prose; 16–24px+ margins; cut to the 5–7 things that matter, disclose the rest (§3.2–3.3, §8.4) |
| 15 | Everything shown at once: 12 actions, 40 options, endless one-page dump | Progressive disclosure; chunk into ~3–5 groups; steps for complex tasks (Hick/Miller, §3.4) |
| 16 | Primary CTA at top / tiny / far from its object; 24px icon buttons on mobile | CTA big, near its object, in thumb zone on mobile; hit areas 44–48px, ≥8px apart (§3.4 Fitts, §7) |
| 17 | Bottom nav with 7 items, icons only, or primary nav hidden in a top hamburger | Bottom nav 3–5, icon + label, top-level only (§7.3) |
| 18 | Chartjunk: 3D pies, gradient area fills, heavy grids, legend far from data | Flat, direct-labeled, faint-or-no gridlines; bars start at zero; chart type from the table in §8.1 (§8.2) |
| 19 | Pie/donut for 8 categories; line chart for categories; chart where a table is faster | Re-pick by question (§8.1); <20 exact values → table |
| 20 | Bare KPI numbers ("4.2%") with a green up-arrow for a bad metric | Add comparison + period; color follows *goodness*, arrow follows direction (§8.4) |
| 21 | Full-grid tables, wrapped cells, mixed row heights, no sticky header | Horizontal hairlines only, one-line cells, 40–52px rows, sticky header (§8.3) |
| 22 | Dark mode = inverted colors, pure black bg, saturated accents, shadow elevation | #121212 base, lighter = higher, desaturated light accents, re-test contrast per surface (§6.4) |
| 23 | Decorative emoji/icons per nav item, inconsistent icon styles, icon-only buttons with invented icons | One icon set/style; conventional icons; label anything non-obvious (§1.2, §2 closure) |
| 24 | Redundant content: heading restated as subheading, same datum shown 3 ways, boilerplate captions | Delete anything that doesn't add information — if removing it loses nothing, it was noise (Nielsen #8, §8.4) |
| 25 | Only the happy state designed | Design loading / empty / error / stale states for every data surface (§8.4) |
| 26 | Hover-only actions; content hidden behind interaction with no affordance | Everything essential visible or clearly signposted; hover enhances, never gates (§7.1) |

**30-second pre-ship audit:** ☐ Squint test passed ☐ One primary action ☐ All spacing on 4/8 scale ☐ All text ≥4.5:1 ☐ Numbers tabular + right-aligned ☐ Targets ≥44px ☐ No color-only meaning ☐ No element I can't justify in one sentence.

---

## Could Not Verify / Caveats

- **Z-pattern** is a widely used layout heuristic (Gutenberg-derived), not an NN/g eyetracking-documented pattern; NN/g documents F, layer-cake, spotted, and marking patterns. Flagged in §4 rather than presented as research.
- **Miller's "7±2"** is routinely misapplied to menus/UI item counts; the report follows the Cowan revision (~4±1 for novel material) and NN/g's position that it constrains memory load, not visible options.
- Exact Apple HIG wording on 44pt and Hoober's percentages were corroborated via multiple secondary summaries in the index, not by opening Apple's HIG pages directly (they render poorly to text extraction); the numbers (44pt / 48dp / 24px WCAG floor) agree across all sources consulted with no dissent.
- Infographic heuristics "12/3/1" and "3 colors" from practice guides are discipline aids, not research findings, and are labeled as such in §9.
- No sources disagreed on any load-bearing number (contrast ratios, target sizes, spacing base, line-length range).

## Sources

All read 2026-12-04. **[verified live]** = opened in research browser; others **[index]**.

1. Williams, *The Non-Designer's Design Book* via UW–Madison DesignLab — CRAP definitions [index] https://designlab.wisc.edu/resources/design-tips-and-tricks/crap-principles/
2. Williams via TCU Center for Digital Expression — direct quotations [index] https://cdex.tcu.edu/resources/tech/document-design/
3. Gestalt principles in UI (NN/g: Harley, Pernice; Palmer 1992 common region) [index] https://typenorm.com/articles/gestalt-principles-in-ui-design
4. MDN / WCAG — Color contrast: AA 4.5:1 & 3:1, AAA 7:1 & 4.5:1, non-text 3:1 **[verified live]** https://developer.mozilla.org/en-US/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable/Color_contrast
5. Material Design 3 — Typography: roles, 1.2/1.5 line heights, tabular numbers, 3:1/4.5:1 **[verified live]** https://m3.material.io/styles/typography/applying-type
6. Material Design — Dark theme: #121212, elevation overlays 0–16%, 15.8:1, desaturation **[verified live]** https://m2.material.io/design/color/dark-theme.html
7. Material Design — Layout/metrics: 8dp grid, 4dp type/icon grid, 48×48dp targets, 16dp margins [index] https://m1.material.io/layout/metrics-keylines.html
8. Touch-target synthesis — Apple 44pt, Material 48dp, WCAG 2.2 AA 24px / AAA 44px, 8px gaps [index] https://www.cssmates.com/touch-friendly-button-sizes-the-minimum-tap-target-dimensions-for-mobile-web-design/
9. Laws of UX / cognitive foundations (Fitts, Hick–Hyman, Miller/Cowan, Sweller) [index] https://github.com/ryanthedev/design-for-ai/blob/HEAD/skills/usability/references/usability-principles.md
10. NN/g visual hierarchy (Gordon) — ≤3 size levels, squint test [index] https://github.com/bihanikeshav/fixmyslop/blob/HEAD/docs/design-research/visual-hierarchy.md
11. NN/g scanning patterns (Nielsen 2006; Pernice) — F, layer-cake, spotted [index] https://attck.com/blog/how-users-see-scan-and-ignore/
12. Typography scale system — ratios 1.2/1.25, Material 3 & Carbon scales [index] https://lucky.graphics/learn/typography-scale-system-guide/
13. Bringhurst line length/whitespace — 45–75 cpl [index] https://blakecrosley.com/blog/nothing-is-structural and https://design.verdigris.co/foundations/typography.html
14. Japanese typography — line-height 1.7–2.0, letter-spacing 0.04–0.1em, kinsoku, sizes [index] https://www.typingmind.com/skills/reason-machines-awesome-design-md-jp and https://raginibuilds.com/explainers/cjk-typography
15. Font synthesis / faux bold & italic in CJK [index] https://css.dev/properties/font-synthesis
16. Hoober thumb research & mobile-first relocation patterns [index] https://ramoslabs-ds.edwardramosp.workers.dev/patterns/mobile-first/
17. Bottom navigation & thumb zones — 3–5 items, 56–64px bar [index] https://www.fatcowwebdesign.com/how-to-design-a-mobile-bottom-navigation-bar-icon-count-labels-and-thumb-zones/page/2/?et_blog
18. Tufte skill — chart-choice decision tree, data-ink, small multiples [index] https://github.com/kogakure/skills/blob/HEAD/infographics/tufte/SKILL.md
19. Data-visualization design — encoding accuracy, integrity [index] https://software-engineering-guide.github.io/en/topics/05-10-data-visualization-design/
20. Data table design — right-aligned numbers, 52dp Material rows, Carbon density scale [index] https://brainy.ink/paper/data-table-design
21. Tables with lots of data (NN/g / GOV.UK derived checklist) [index] https://uxpickle.com/designing-tables-with-lots-of-data/
22. SaaS dashboard principles (NN/g, WCAG) — 5–7 metrics, comparison per number, never color alone [index] https://www.hatypo.studio/insights/saas-dashboard-design-12-principles-for-data-heavy-products
23. Nielsen heuristic #8 & dashboards / Tufte chartjunk [index] https://playfairdata.com/how-nielsens-usability-heuristics-apply-to-visual-analytics/
24. Infographic design — one message, reading path [index] https://www.sbtexmedia.com/blog/infographic-design-guide.html and https://www.ff2d.com/infographic-design-layout-tips-for-non-designers-9-rules-to-organize-data-clearly/ and https://libguides.du.edu/c.php?g=90705&p=11723115
