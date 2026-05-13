# Anthropic Brand Reference

Source-of-truth brief for redesigning collateral in Anthropic's official identity. All decisions below are concrete - hex values, font names with PowerPoint-safe fallbacks, layout rules. Use this verbatim.

Triangulated from: Anthropic's official `anthropics/skills/brand-guidelines` repo (canonical), the live anthropic.com site, type.today's Styrene case study, and several brand-asset aggregators. Where sources disagreed I have flagged it and chosen the value from the official Anthropic skill.

## Palette (5 colours, hex codes)

| Role | Hex | Name | Notes |
|---|---|---|---|
| Paper (page background) | `#FAF9F5` | "Light" / warm cream | The signature Anthropic canvas. Distinctly warm, NOT cool grey-white. This is non-negotiable - it is the single biggest visual signal of "Anthropic". |
| Paper-strong (cover, section markers, subtle panels) | `#E8E6DC` | "Light Gray" / warm stone | Used for cards, cover panels, subtle background blocks. Sits one notch darker than Paper but still warm. |
| Ink (primary text) | `#141413` | "Dark" / near-black | Not pure black. A warm near-black with a hint of brown. Use for all body text and headings on Paper. |
| Ink-soft (secondary text, eyebrows, captions) | `#B0AEA5` | "Mid Gray" / warm grey | For metadata, eyebrow labels, dates, footer chrome, secondary text. Warm-toned, never cool slate. |
| Accent (signature coral) | `#D97757` | "Orange" / Anthropic coral | The signature CTA / highlight colour. Warm, slightly muted, on the orange side of coral. Use sparingly - one accent per slide max for highlights, drop caps, rule lines, callout boxes. |

**Optional secondary accents** (use only if a chart/diagram needs more than one colour):
- Blue `#6A9BCC` (warm dusty blue)
- Green `#788C5D` (sage / olive)

These rotate in sequence for non-text shapes (charts, diagrams) but should not appear in body text or headlines.

**Source disagreement note:** Mobbin and BrandColorCode list the coral as `#CC785C` and `#DE7356` respectively. The official Anthropic skill uses `#D97757`. Use `#D97757` as the canonical accent.

## Fonts

### MANDATORY - embed these Google Fonts in every rendered HTML

The renderer MUST include this `<link>` block in the `<head>` of every HTML file produced under this brand, BEFORE the `<style>` block. Without this the deck falls back to Georgia/Arial and looks generic:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Lora:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

The font stacks below assume Poppins (headlines), Lora (body serif), and Inter (UI/data) are loaded via the link above. The licensed fonts (Styrene, Tiempos) are listed first in the stack but fall back to these Google Fonts substitutes when not installed - which is the expected case in any browser other than yours. If the renderer omits the `<link>`, the deck FAILS the brand check.

### Heading face
- **Primary (web/Anthropic.com):** Styrene B / Styrene A (sans-serif, custom-licensed from Commercial Type, designer Berton Hasebe). Used at heading sizes with normal-to-medium tracking.
- **Anthropic skill substitute:** Poppins (Google Fonts, free).
- **PowerPoint-safe fallback:** Arial, weight Bold or Semibold, slightly tightened tracking (-10 to -15 in PPT units).
- **CSS stack:** `"Styrene B", "Styrene A", "Poppins", "Inter", "Helvetica Neue", Arial, sans-serif`
- Use sentence case, not title case. Headings are typically `font-weight: 500-600`, not 700+. Avoid heavy/black weights.

### Body face
- **Primary (web - long-form / research / news):** Tiempos Text or "Anthropic Serif" (custom serif by Klim Type Foundry). Anthropic uses serif for body in editorial / research / news contexts to feel humanist and authoritative.
- **Primary (web - product/UI):** Styrene B Regular for tighter UI elements; Anthropic Sans on product surfaces.
- **Anthropic skill substitute:** Lora (Google Fonts, free) - this is the prescribed deck-safe substitute the official skill specifies, and it is the right call for a PPTX deliverable.
- **PowerPoint-safe fallback:** Georgia for body, Arial for any UI/data labels.
- **CSS stack (body serif):** `"Tiempos Text", "Anthropic Serif", "Lora", Georgia, "Times New Roman", serif`
- **CSS stack (body sans, when needed for data/captions):** `"Styrene B", "Inter", "Söhne", "Helvetica Neue", Arial, sans-serif`
- Body weight: Regular (400). Line-height generous (1.5-1.6).

### Eyebrow / small caps treatment
- Face: same as body sans (Styrene B / Inter / Arial fallback), NOT the serif.
- Size: roughly 60-70% of body size (e.g. 10pt eyebrow on 14pt body).
- Treatment: ALL CAPS, letter-spacing `0.08em` to `0.12em` (tracked, not tight).
- Colour: `#B0AEA5` (Ink-soft) when neutral, or `#D97757` (Accent) when flagging a section break or category.
- Weight: Regular or Medium - never Bold.

## Layout principles

### Grid
- **12-column grid** with generous gutters (~24px / 0.25in feel at 16:9 deck scale).
- Most content sits on a 6-8 column inset, leaving wide margins. Anthropic's site is famously **un-squeezed** - lots of empty Paper around the active area.
- For an 8-slide deck (16:9, 13.33in x 7.5in), use a 1in outer margin minimum, 1.25in preferred. No edge-to-edge text.

### Margins
- **Generous, asymmetric.** Top margin slightly larger than bottom. Left margin can be larger than right to leave room for an eyebrow / page chrome column.
- Whitespace is the design - resist filling it.

### Section number treatment
- Format: `01` / `02` / `03` (zero-padded, two-digit).
- Face: Heading sans (Styrene / Poppins / Arial Bold).
- Colour: `#D97757` (Accent) or `#B0AEA5` (Ink-soft). Pick one and use it consistently throughout the deck.
- Position: top-left of slide, above eyebrow, separated by a thin horizontal rule (`#E8E6DC`, 1px).
- Size: similar to body size, NOT oversized. Anthropic does not do giant marquee numerals.

### Footer chrome (running heads, page numbers, brand wordmark)
- Footer runs across the bottom margin with a single hairline rule (`#E8E6DC`, 0.5pt) above it.
- **Left:** running head - the deck title in eyebrow style (ALL CAPS, tracked, `#B0AEA5`).
- **Right:** page number `01 / 08` in matching eyebrow style.
- **Centre or far-right:** Anthropic wordmark in `#141413`, sized small (~14-16pt at 13.33in slide width).
- No drop shadows, no boxes, no decorative dividers. A single hairline rule is the only separator.

### Eyebrow handling
- Sit eyebrows directly above headings, separated by a small gap (~12px / 0.15in).
- ALL CAPS, tracked `0.08em+`, sans-serif, `#B0AEA5` for category / `#D97757` for emphasis.
- Examples that fit Anthropic's tone: `RESEARCH`, `PLAYBOOK`, `CHAPTER 03`, `INTERNAL`. Avoid jargon eyebrows like `THOUGHT LEADERSHIP` or `INSIGHTS DECK`.

### Italic standfirst convention
- **Yes.** Anthropic's editorial pages use an italic serif standfirst (a one-sentence opener at slightly larger size, italic, in `#141413` or `#B0AEA5`) below the headline before the body begins.
- For deck use: opening slide and section openers can use a 1-2 sentence italic serif standfirst at ~22pt to set up the chapter.
- Body proper resumes in upright Regular serif.

### Rules and dividers
- Hairlines only. `#E8E6DC` at 0.5pt-1pt.
- Coral accent rule (`#D97757`, 1.5pt, ~30-50pt long) above an eyebrow or after a section number is the one allowed "graphic" flourish.

### Imagery
- If imagery is used: line illustrations, abstract geometric primitives, or sparse photography on cream backgrounds. Anthropic increasingly uses bespoke abstract geometric "Project Glasswing"-style illustrations. For this deck, restraint - probably no imagery.

## Mood-board paragraph

An Anthropic-branded deliverable feels like a thoughtful research paper, not a sales deck. Warm cream paper instead of cold corporate white; near-black warm ink instead of pure black; a single coral accent that does the work of every gradient and drop shadow combined. Headlines are restrained sentence-case sans-serif at humane sizes; body is set in a generous serif at long line-heights, breathing. The page is mostly empty - margins are wide, columns are inset, hairline rules and tracked small-caps eyebrows do all the chrome. Read together, the moves signal patience, intellectual seriousness, and humanism. Confident enough to leave space, careful enough to keep colour to one accent.

## Anti-patterns (NEVER do)

- No pure white (`#FFFFFF`) backgrounds. Cream `#FAF9F5` only.
- No pure black (`#000000`) text. Warm near-black `#141413` only.
- No deep navy or corporate blue as a primary colour. Anthropic is explicitly counter-positioned against OpenAI slate, Google blue, Microsoft cyan.
- No glossy gradients, no chrome, no glassmorphism, no neumorphism.
- No drop shadows on any element. Flat design, hairline rules only.
- No stock photography of business people, handshakes, or generic tech imagery.
- No Helvetica, no chunky bold sans (Montserrat Black, Bebas Neue, Roboto Black).
- No multiple accent colours competing - one coral hit per slide max.
- No edge-to-edge content. Always respect the wide margin.
- No title case headlines (`The Senior Relationship Playbook`). Use sentence case (`The senior relationship playbook`).
- No icons on every bullet. Restraint - words do the work.
- No uppercase headlines. Eyebrows yes, headlines no.
- No em dashes in body text - use hyphens (Freddie's house rule, also fits Anthropic's restrained register).
- No emoji.
- No coloured callout boxes with rounded corners and pastel fills. If a callout is needed, use a thin coral rule on the left edge and indent.

## Logo

- **Official wordmark:** Anthropic in their custom Styrene-derived sans-serif, available on Brandfetch, Wikimedia Commons, and Worldvectorlogo.
- **Direct SVG (Wikimedia, public-domain version):** https://commons.wikimedia.org/wiki/File:Anthropic_logo.svg
- **Brandfetch (multi-format):** https://brandfetch.com/anthropic.com (free brand kit; SVG + PNG available)
- **Worldvectorlogo:** https://worldvectorlogo.com/logo/anthropic-1
- **Recommended use in this deck:** wordmark in `#141413` at footer-right of every slide. Approximate width: 1.0-1.2in at 13.33in slide width. Keep clear-space at least the height of the wordmark on all sides.
- **Do not** recolour the wordmark to coral. Do not place it on the coral accent. Do not lock it up with anything.

## One-line palette + font summary

`Paper #FAF9F5 / Paper-strong #E8E6DC / Ink #141413 / Ink-soft #B0AEA5 / Accent #D97757`. Headings: Styrene B (or Poppins / Arial Bold fallback). Body: Tiempos / Anthropic Serif (or Lora / Georgia fallback). Eyebrows: sans, ALL CAPS, tracked 0.1em, `#B0AEA5` or `#D97757`.
