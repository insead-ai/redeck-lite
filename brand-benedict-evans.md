# Benedict Evans Brand Reference

Source-of-truth brief for redesigning collateral in Benedict Evans' presentation identity. All decisions below are concrete - hex values sampled directly from his 2025 Autumn "AI eats the world" deck (PDF rendered at 1.5x and pixel-counted), font names extracted from the embedded font table of the same PDF, layout proportions measured from the rendered slides. Use this verbatim.

The Benedict Evans look is the gold standard for the "trusted analyst" register: an investor or strategist showing up with a calmly authoritative, almost editorial deck. It reads as serious without being corporate, confident without being loud, data-rich without being cluttered. Pages 16:9, 1920x1080.

## Palette (5 colours, hex codes)

| Role | Hex | Name | Notes |
|---|---|---|---|
| Paper (page background) | `#F0F0F0` | Pale stone | The signature canvas. A cool-warm neutral grey, not white, not cream. Sits underneath every content slide, with the content typically placed on a `#FFFFFF` card. The slight tonal step between page and card is a defining move. |
| Card (content panel, white space) | `#FFFFFF` | Paper white | Content lives on a white card, set inside the paler grey canvas. Used for charts, body copy, diagrams. Pure white, not cream. |
| Ink (primary text, headlines, body) | `#525252` | Charcoal | Dark warm grey, decisively NOT pure black (`#000000`). All headlines, body copy, axis labels, dark chart series sit here. The deliberately-soft ink is what gives the deck its calm, editorial feel - black would feel corporate, charcoal feels considered. |
| Ink-soft (standfirst, source lines, footer chrome, page numbers) | `#7F7F7F` | Mid grey | Used for sub-headlines / standfirsts, footer brand line, page numbers, "Source: Gartner" credits, chart legend labels. Sits roughly halfway between `#525252` ink and `#F0F0F0` page. |
| Accent (signature red) | `#EA483E` | Evans red | The single, instantly-recognisable colour. A warm tomato red, slightly orange-leaning, NOT crimson and NOT scarlet. Used everywhere: cover/closing solid backgrounds, the one highlighted bar/line in every chart, the one highlighted word/label, hairline rules under cover titles, pull-quote text. One accent colour does the job of every gradient on this earth. |

**Optional secondary tints** (used inside charts when a series needs to be distinguished without competing with the accent):

| Role | Hex | Use |
|---|---|---|
| Pink-soft (secondary chart series) | `#F8DAD8` | A washed-out tint of the accent for "all others" chart series. Communicates "this is the same colour family, but secondary". |
| Dark chart series | `#525252` | Same as ink. The default non-highlighted chart series. |

That's it. No blues, no greens, no yellows. Anywhere you'd reach for a second accent, ask whether the slide really needs it - the Benedict Evans rule is one accent, used decisively.

## Fonts

Both faces are **Luzi Type Foundry** typefaces (the foundry's web is `luzitype.com`). Confirmed by extracting the embedded font table from `2025-Autumn-AI.pdf` - the file ships nine subsets: `MessinaSans-Bold/Book/SemiBold/Regular`, `MessinaModern-Regular/Book/SemiBold/Bold/RegularItalic`. Messina Modern is a contemporary slab-ish serif (Luzi calls it a "modern" serif - rationalist, slightly slab character on the heavier weights). Messina Sans is its humanist sans companion.

### MANDATORY - embed these Google Fonts in every rendered HTML

The renderer MUST include this `<link>` block in the `<head>` of every HTML file produced under this brand, BEFORE the `<style>` block. Without this the deck falls back to Georgia/Arial and looks generic:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Roboto+Slab:wght@300;400;500&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

The font stacks below assume Roboto Slab (headlines) and Inter (body, captions, chrome) are loaded via the link above. Messina Modern and Messina Sans are listed first in the stack but fall back to Roboto Slab and Inter when not installed - which is the expected case. If the renderer omits the `<link>`, the deck FAILS the brand check.

### Heading face - Messina Modern

- **Primary:** Messina Modern Regular (most titles), Messina Modern Book (subtler headers and the "Thank you" / "AI eats the world" cover treatments). Italic variant is reserved for emphasis inside body, not used in titles.
- **Character:** Squared but warm serifs, geometric counters, ample x-height, modern proportions. Reads as serious-and-current, not vintage. Closest commercial substitutes (in order of fidelity):
  1. **Roboto Slab Regular** (Google Fonts, free) - the best deck-safe substitute. Has the same geometric slab feel and works at large sizes.
  2. **Roslindale Display Narrow** (David Jonathan Ross, paid) - if budget allows; sharper, more editorial.
  3. **Caladea** or **Source Serif Pro** as a last resort if a slab isn't available - both lose the slab character but keep the modern serif rationalism.
- **PowerPoint-safe fallback:** Rockwell Light or Georgia. Avoid Times New Roman - too "business letter".
- **CSS stack:** `"Messina Modern", "Roboto Slab", "Roslindale Display Narrow", "Source Serif Pro", Georgia, "Times New Roman", serif`
- **Sentence case ALWAYS.** Never title case. Headlines like "The next platform shift", "Early leaders often disappear", "Nvidia can't keep up" - first word capitalised, everything else lower except proper nouns.
- **Weight: Regular (400) at the largest sizes (60-72pt cover), Book (typically 350) at content-slide title sizes (~36-44pt).** Never Bold. Bold slab feels heavy and corporate.
- **Tracking:** Slightly negative at large sizes (-1 to -2% / -10 to -20 PPT units). Default at body sizes.

### Body face - Messina Sans

- **Primary:** Messina Sans Book for standfirsts and body, Messina Sans Regular for chart labels and captions, Messina Sans SemiBold for the bold author-name in footers and rare emphasised tokens (e.g. "Source: Gartner" where Source is bolded).
- **Character:** Humanist sans, neutral-warm, optical correctness at small sizes. Quietly engineered.
- **Closest substitutes (in order of fidelity):**
  1. **Inter Regular / Medium** (Rasmus Andersson, free, web + GFonts) - the best free substitute. Matches the humanist warmth.
  2. **Söhne** or **GT America** (paid) - higher fidelity if budget allows.
  3. **Source Sans 3** (Adobe, free) as a fallback.
- **PowerPoint-safe fallback:** Arial. Helvetica Neue if you have it. NOT Calibri (too soft and Microsoft-looking).
- **CSS stack:** `"Messina Sans", "Inter", "Söhne", "GT America", "Helvetica Neue", Arial, sans-serif`
- **Weights used:** Book (~350) for standfirsts and body. Regular (400) for chart labels. SemiBold (~600) sparingly, for the "Benedict Evans" author byline in footer and key emphasised words.

### Eyebrow / small-caps treatment

Notable: **Benedict Evans does NOT use tracked all-caps eyebrows.** No "RESEARCH" or "CHAPTER 02" labels above headlines. The titles do all the heavy lifting on their own.

Where there IS metadata (footer, source lines), it sits in plain Messina Sans Book at ~14pt in `#7F7F7F` mid grey, with a literal en-dash separator: `Benedict Evans  ––  November 2025    20`. No tracking, no caps, no decoration.

If you must add an eyebrow on a non-Evans slide that still wants to feel Evans-y: keep it sentence case and small (~14pt), in mid-grey. Resist the urge to track it.

## Layout principles

### Canvas

- **Slide size: 16:9, 1920x1080 (or 13.33in x 7.5in for PPT).**
- **Page background: `#F0F0F0`** edge-to-edge. ALWAYS.
- Content slides have a **white card (`#FFFFFF`) overlaid on the page**, leaving:
  - A **header band** of pale grey (`#F0F0F0`) along the top, ~280px / 1.25in tall, containing only the title and one-line standfirst.
  - A **footer band** of pale grey along the bottom, ~140px / 0.65in tall, containing only chrome (source line at left, brand+date+page at right).
  - A **white content region** in between, where charts, diagrams, body live.
- This three-band structure (grey / white / grey) is the single most distinctive layout signature of the Evans deck. Don't break it.

### Margins

- **Generous, asymmetric.** Title and standfirst are LEFT-aligned, sitting roughly 12% in from the left edge (~230px / 1.25in). They never centre.
- Footer left-aligned source line at the same 12% indent. Footer right-aligned brand/date/page at ~12% in from the right edge.
- Content card content sits with at least 80-100px breathing room on left and right.
- **Whitespace is not decoration - it's the design.** A typical Evans content slide is ~40-60% empty space. He resists filling.

### Title and standfirst (every content slide)

- **Title:** Messina Modern Regular, ~44pt, ink `#525252`, sentence case, sits ~80px down from the top edge.
- **Standfirst (sub-title):** Messina Sans Book, ~22pt, ink-soft `#7F7F7F`, sits ~10px below the title. ONE LINE only - if it doesn't fit on one line, the standfirst is too long.
- **No rules between title and standfirst.** No accent line. They just sit, breathing.
- Title and standfirst together NEVER exceed the grey header band height (~280px). If they'd overflow, the title is too long - shorten it.

### Section number / chapter treatment

Notable absence: **there is no zero-padded section numeral system.** Pages are numbered sequentially in the bottom-right footer (`20`, `60`, `90` - just the integer, no leading zero, no `01 / 90` format).

Section dividers, when used, are full-bleed accent-red slides (see "Section dividers" below) rather than numerated chapter pages.

### Footer chrome (running heads, page numbers, brand wordmark)

- **Footer band: `#F0F0F0` page-background colour** (no separate fill colour - it's the page showing through).
- **Far-left:** "Source: ___" line in `#7F7F7F` Messina Sans Book ~14pt, lower-cased, no all-caps. Omitted if the slide has no data.
- **Far-right:** Three elements separated by spaces:
  1. **`Benedict Evans`** in Messina Sans SemiBold ~14pt, `#7F7F7F` mid-grey.
  2. **`  ––  `** literal double-en-dash (or a single em-dash, hex `–` `–` or `—`) flanked by single spaces, in Messina Sans Book.
  3. **`November 2025`** (deck date) in Messina Sans Book ~14pt, `#7F7F7F`.
  4. **`    20`** large gap, then the page number, integer only, Messina Sans Book ~14pt, `#7F7F7F`.
- **No hairline rules separating the footer from the body.** The grey-band-against-white-card boundary IS the separator.
- No drop shadows. No boxes. No decorative dividers anywhere.
- **NB:** Freddie's house rule says "no em dashes in body text". The footer en/em dash here is brand-specific layout chrome (not body prose) and IS part of the Evans signature - keep it. If you want to comply with the house rule strictly, substitute a single hyphen with extra spaces: `Benedict Evans   -   November 2025`.

### Charts and diagrams

The deck is data-heavy and the chart language is the most copied piece of Evans' identity. Rules:

- **Background:** White card (`#FFFFFF`).
- **Axis lines:** Hairline (~0.5-0.75pt), `#7F7F7F` ink-soft. NEVER black.
- **Axis labels:** Messina Sans Regular ~16-18pt, `#525252` ink.
- **Chart title (above the chart):** Messina Sans Regular ~20pt, `#525252` ink, sentence case, e.g. "Global PC unit sales share" or "Quarterly revenue ($bn)".
- **Series colours, in priority order:**
  1. **Default series:** `#525252` charcoal.
  2. **Highlighted series (the one you want the reader to look at):** `#EA483E` Evans red.
  3. **Tertiary series (only if needed):** `#F8DAD8` pink-soft (a tint of the accent).
- **No colour legend overload.** Three colours max in any chart. Two is preferred.
- **Legend:** Top-left of the chart, small (`#525252` ink, ~14pt), with hairline rule colour-swatches matching the line/bar colour.
- **No gridlines** on the chart background, OR ultra-faint dotted gridlines at major y-tick values only (`#E0E0E0`, dotted, 0.5pt). Default to no gridlines.
- **Source line** in the footer, NEVER on the chart itself. `Source: Gartner` / `Source: Companies` / `Source: BLS, ONS`.

### Diagrams (circles, flow arrows, simple geometric shapes)

When Evans steps away from charts and uses freeform diagrams (e.g. the "Mainframes → PCs → Web → Smartphones → Generative AI" timeline, or the "Is this just early?" three-circles slide):

- **Filled shapes:** Either `#525252` charcoal (default) or `#EA483E` Evans red (the one you want highlighted).
- **Text inside filled shapes:** White (`#FFFFFF`), Messina Sans Book, sentence case.
- **Arrows:** `#7F7F7F` mid-grey (default) or `#EA483E` (the future / hypothetical / the one you're predicting). Solid for reality, dotted for hypothesis.
- **No drop shadows. No 3D. No bevels.** Flat shapes only. The visual interest comes from one accent on a calm canvas, not from chart-junk.

### Pull-quote / quote-only slide

When Evans wants a slide to land hard, he goes full quote:

- **Background:** Page grey (`#F0F0F0`). NO content card behind the quote.
- **Quote text:** Messina Modern Book, ~52-60pt, `#EA483E` Evans red. Sentence case. Curly quotation marks (`"` and `"`).
- **Attribution:** Messina Modern Book, ~36-44pt, `#EA483E` red, on its own line below the quote with a generous gap (~120px).
- **Optional white card behind the quote text** for separation from the page grey - see slide 60 of 2025 Autumn deck. The card sits inset, white, no border, no shadow.
- **No quote glyph.** No giant decorative quotation mark. The red type IS the visual.

### Cover and closing slide

- **Full-bleed `#EA483E` red background.**
- **Centred-low title block** (NOT vertically centred - sits at ~30-40% down the page).
- **Title:** Messina Modern Regular ~80-100pt, white (`#FFFFFF`), sentence case. e.g. "AI eats the world", "Thank you".
- **Author / date / URL block** sits ~50% lower than the title, also left-aligned at the same indent:
  - `Benedict Evans` in Messina Sans SemiBold ~22pt, white.
  - `November 2025` in Messina Sans Book ~22pt, white.
  - `www.ben-evans.com` in Messina Sans Book ~22pt, white.
- **Single white hairline rule** below the author block, full-width of the title column, ~1pt. The ONLY decoration.
- The closing slide ("Thank you") repeats this exact treatment - cover and close are visually identical except for the title text. Powerful bookending.

### Section divider slides

When transitioning between major sections, Evans uses a full-bleed red slide (same red `#EA483E`) with just the section title in white Messina Modern Regular, centred. Same chrome rules as the cover. Used sparingly - 2-3 times in a 90-slide deck.

### Imagery

- **Almost none.** Evans rarely uses photography. The deck is words, charts, and simple geometric diagrams.
- When images do appear, they're product screenshots (small, inset, with white space around) or tiny logos arranged in a grid (when surveying a market).
- **Never:** stock photography, business-people-in-meetings, generic "AI brain" art, cityscape skylines.

### Rules and dividers

- **Hairlines only.** `#7F7F7F` at 0.5pt, used only for chart axes.
- **The single white rule** under the cover author block is the one allowed brand flourish.
- **No rules between title and standfirst, no rules in the body, no rules in the footer.** The grey/white band system replaces them.

## Mood-board paragraph

A Benedict-Evans-branded deliverable feels like reading a really good Financial Times feature: pale-grey paper, charcoal slab-serif headlines that sit calmly without shouting, one warm tomato-red accent that earns its presence on every slide it appears on. Charts are spare, axes are hairline grey, source lines are quiet. The page breathes - 40-60% of every slide is empty by design. There is no all-caps shouting, no corporate gradient, no "AI brain" stock photography. The tone is "I have done the analysis and here is what I see" - confident, dry, slightly dry-humoured, slightly British. Read together, the moves signal patience, intellectual seriousness, and analytical credibility. Authoritative without being arrogant, simple without being thin, clear without being condescending.

## Anti-patterns (NEVER do)

- No pure white (`#FFFFFF`) page backgrounds. The page is `#F0F0F0` pale grey, ALWAYS. (The white shows up only as the content card layered on top.)
- No pure black (`#000000`) text. Charcoal `#525252` only. Pure black breaks the calm.
- No deep navy, corporate blue, green, or any colour that isn't Evans red. The whole identity rests on the discipline of one accent.
- No glossy gradients. No chrome. No glassmorphism. No neumorphism. No drop shadows on ANY element.
- No icon library. No bullet icons, no emoji, no decorative pictograms.
- No stock photography of business people, handshakes, "AI" brain art, or generic tech imagery.
- No Helvetica, no Calibri, no Times New Roman as titling face. Messina Modern (or Roboto Slab as substitute) ONLY for headlines.
- No tracked all-caps eyebrows (`RESEARCH`, `CHAPTER 02`). Evans does not do this. Resist the urge to add them.
- No multiple accent colours competing - one Evans-red hit per slide max. If a chart needs a third colour, it's the pink-soft tint, never blue or green.
- No edge-to-edge content. Always respect the title-band / content-card / footer-band three-zone structure.
- No title case headlines (`The Next Platform Shift`). Use sentence case (`The next platform shift`).
- No bold weights on titles. Regular or Book only. Bold slab feels corporate.
- No animated transitions, no slide-in effects. Static, considered, calm.
- No giant decorative quotation marks framing pull quotes. The red type IS the visual.
- No pie charts. Evans never uses them in the decks I sampled. Stacked bars or line charts only.
- No "thank you" slide with confetti, photos, contact icons. The closing slide is identical to the cover - red, slab title, simple author block, hairline rule. Repeat the bookend.

## Logo / wordmark

Evans does not use a logo per se. His "wordmark" IS his name set in Messina Sans SemiBold, sitting in the footer-right of every content slide as `Benedict Evans` in mid-grey. That's the entire identity - a name, set in a confident humanist sans, repeated quietly in the chrome.

If you're applying this brand to non-Evans collateral, treat it as Apple-style: the name-as-wordmark goes in the same chrome position (footer-right, semibold mid-grey), and the deck is otherwise unbranded.

## One-line palette + font summary

`Page #F0F0F0 / Card #FFFFFF / Ink #525252 / Ink-soft #7F7F7F / Accent #EA483E (+ Pink-soft #F8DAD8 for chart secondary)`. Headlines: Messina Modern Regular (or Roboto Slab / Georgia fallback). Body and chrome: Messina Sans Book (or Inter / Arial fallback). Sentence case, no eyebrows, no rules, three-band layout (grey-header / white-card / grey-footer), one Evans-red accent per slide.

## Source evidence

Brand reference compiled from these primary artefacts on 2026-05-10:

- **PDFs sampled:**
  - `https://www.ben-evans.com/s/2025-Autumn-AI.pdf` (90 slides, November 2025) - primary reference.
  - `https://www.ben-evans.com/s/2025-Spring-AI.pdf` - confirms palette consistency.
  - `https://www.ben-evans.com/s/AI-eats-the-world.pdf` (2024 edition) - confirms palette consistency across years.
- **Local cache:** `~/Downloads/benedict-evans-pdfs/` (PDFs + rendered PNG samples at 1.5x).
- **Hex values** sampled directly from rendered PNGs of slides 1, 2, 5, 20, 40, 60, 90 using `PIL.Image.getpixel` and dominant-colour `Counter`.
- **Font names** extracted from PDF font table via `fitz.Page.get_fonts(full=True)` - confirmed Messina Modern + Messina Sans (Luzi Type Foundry).
- **Layout proportions** measured from the rendered 2880x1620 (1.5x scaled) slide PNGs.

Written: 2026-05-10
