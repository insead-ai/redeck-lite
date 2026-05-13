# Spider-Man Brand Reference

Source-of-truth brief for redesigning collateral in the Spider-Man visual identity. All decisions below are scouted from the canonical Spider-Man visual language: the Steve Ditko original Amazing Fantasy #15 (1962), the Sam Raimi film trilogy's comics-on-screen treatment, and the *Into the Spider-Verse* (2018) / *Across the Spider-Verse* (2023) halftone-and-Ben-Day-dot language that has become the modern reference. Use this verbatim.

The Spider-Man look is the gold standard for the "kinetic-comic-book" register: an identity that reads as confident, kinetic, colour-saturated, and unmistakably American-comic in heritage. It is the deliberate opposite of the Benedict Evans "calm analyst" register - same content can land in either, and the brand carries the difference. Pages 16:9, 1920x1080.

## Palette (5 colours, hex codes)

| Role | Hex | Name | Notes |
|---|---|---|---|
| Paper (page background) | `#0B0F2D` | Spider blue-black | Deep midnight navy. The canvas. Not pure black (too dead), not royal blue (too corporate). Sits underneath every content slide. Lets the red and white pop without screaming. The colour of a Spider-Man comic at night. |
| Card (content panel, body backdrop) | `#FFE600` | Web yellow | Saturated comic-book yellow. Used as the content panel behind body copy and key callouts - functions like a comic-book speech bubble. NOT pastel, NOT lemon - the warm saturated yellow of an Amazing Fantasy cover. Use as a CARD colour, not full-bleed - it should never dominate, it should punctuate. |
| Ink (primary text, headlines, body) | `#0B0F2D` | Spider blue-black | Same as paper. Body text on the yellow card uses ink. Headlines on the blue paper use either red or white depending on emphasis. The dark ink against yellow is the unmistakable "comic panel" look. |
| Accent 1 (signature red) | `#EE171F` | Spidey red | The hero red. Not crimson (too violet), not fire-engine (too orange). The exact red of the Spider-Man costume in the Raimi films. Used for the single emphasised word per slide, the cover background, the headline on the cover, and any single called-out element. |
| Accent 2 (web silver) | `#FFFFFF` | Web white | Used for the single hairline web-pattern graphics in corners, the cover title text on red, footer chrome, and tertiary text. Pure white - in this brand white is a colour, not a default. |

**Optional secondary tints** (used inside diagrams or for hierarchy):

| Role | Hex | Use |
|---|---|---|
| Highlight blue | `#1B4FE0` | The blue half of the costume. Used SPARINGLY for secondary callouts or chart secondary series. One per slide max. |
| Halftone grey | `#9AA0B5` | A desaturated tint of the blue-black, used for Ben-Day-dot half-tone backgrounds and secondary chart series. |

That's it. The whole identity rests on the comic-book primary triad - red, yellow, blue-black - plus white. Anywhere you'd reach for a sixth colour, ask if the slide really needs it. Spider-Man is a five-colour brand, used decisively.

## Fonts

The Spider-Man visual identity rests on TWO type traditions: the **display lettering** (the logo and headlines, which is custom display - a chunky, slightly skewed grotesque) and the **panel lettering** (the body, which is comic-book hand-letter style - all-caps humanist with a faintly hand-drawn feel).

### MANDATORY - embed these Google Fonts in every rendered HTML

The renderer MUST include this `<link>` block in the `<head>` of every HTML file produced under this brand, BEFORE the `<style>` block. Without this the deck falls back to Impact and looks wrong:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bangers&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```

The font stacks below assume Bangers and Inter are loaded via the link above. If the renderer omits the `<link>`, the deck FAILS the brand check.

### Heading face - Display chunky grotesque

- **Primary (web-safe):** `"Bangers"` (Google Fonts, free) - the best deck-safe match for the chunky comic display feel. All-caps, condensed-ish, slightly imperfect baseline. Reads as comic-book-without-trying-too-hard.
- **Higher fidelity (paid):** `"Komika Display"` or `"Mighty Slab"` if budget allows.
- **PowerPoint-safe fallback:** Impact, Arial Black, or Bebas Neue. Avoid Comic Sans (too on-the-nose, undermines the seriousness underneath).
- **CSS stack:** `"Bangers", "Komika Display", "Impact", "Arial Black", "Bebas Neue", sans-serif`
- **ALL CAPS for headlines.** This is non-negotiable - the comic-book tradition. Sentence-case headlines break the identity.
- **Weight: only the one face.** Bangers has a single weight. Don't substitute in a thinner display - it kills the kinetic energy.
- **Tracking:** Default. Don't over-track or under-track.
- **Size:** Cover titles 100-140pt. Content-slide titles 60-72pt. Both BIG.
- **Slight skew acceptable** (1-3deg italic on headlines) to reinforce kinetic feel. Optional, not required.

### Body face - Humanist sans, all-caps for panel-feel, sentence-case for long body

- **Primary (web-safe):** `"Inter"` Regular for any sentence-case body. `"Bangers"` for all-caps panel labels (titles, callouts).
- **Why split:** Pure comic lettering all-caps everywhere is unreadable past ~30 words. The compromise: titles and callouts in display all-caps, longer body copy in clean humanist sentence-case Inter.
- **CSS stack:** `"Inter", "Söhne", "Helvetica Neue", Arial, sans-serif`
- **Weights used:** Inter Medium (500) for body. Inter SemiBold (600) for the single emphasised word per paragraph. Inter Regular (400) for footer chrome and secondary text.
- **Body size:** 22-28pt depending on slide density.

### Eyebrow / panel-label treatment

Notable: Spider-Man brand DOES use all-caps tracked panel labels. Comic-book panels are labelled "MEANWHILE", "LATER THAT NIGHT", "QUEENS, NEW YORK". For deck use:

- Position: top-left of the white/yellow card, sitting like a comic-panel caption.
- Type: Bangers, ~16-18pt, white on blue paper / blue-black on yellow card.
- Tracking: +5% letter-spacing.
- Content: Sentence-case-when-displayed (e.g. `Meanwhile, in market entry`) or short ALL-CAPS labels (e.g. `THE PIVOT`).

Don't overuse - one panel label per slide max, used for the slides that genuinely benefit from a comic-panel framing.

## Layout principles

### Canvas

- **Slide size: 16:9, 1920x1080.**
- **Page background: `#0B0F2D` blue-black** edge-to-edge by default.
- Content slides use one of two card treatments:
  1. **White card (`#FFFFFF`)** for serious body slides where you want the deck to breathe and the comic feel to recede. The card sits inside the blue paper with a thin red hairline border (1px, `#EE171F`).
  2. **Yellow card (`#FFE600`)** for callout slides, quote slides, and "this is the punchline" moments. The yellow card pops against the blue paper - this is the signature move of the brand.
- A **header band** of blue paper along the top, ~280px tall, contains only the title and (optionally) a panel label.
- A **footer band** of blue paper along the bottom, ~140px tall, contains chrome (slide number in a red comic-burst, brand text at right).

### Margins

- **Generous, but slightly more centred than Evans.** Titles can be left-aligned at 12% indent OR centred for cover/section-divider slides.
- Content card has at least 60-80px breathing room on left and right.
- **Whitespace matters but the brand fills more than Evans does.** A typical Spider-Man slide is ~30-50% empty space. The yellow card and Ben-Day-dot textures fill some of the silence.

### Title and standfirst (every content slide)

- **Title:** Bangers, ~60-72pt, white (`#FFFFFF`) on blue paper, OR blue-black (`#0B0F2D`) on yellow card. ALL CAPS. Sits ~80px down from the top edge.
- **Standfirst (sub-title):** Inter Medium, ~22pt, web silver (`#FFFFFF`) at 80% opacity OR ink-soft `#9AA0B5`, sits ~16px below the title. ONE LINE.
- **Title can be slightly skewed (1-3deg italic) for kinetic feel.** Optional - use on action-y slides, not on data-heavy slides.
- **Optional red hairline rule (~2px, `#EE171F`) between title and standfirst** to evoke comic panel borders. Use 30-50% of slides, not all.

### Section number / chapter treatment

Spider-Man brand uses **red comic-burst slide numbers** in the bottom-right:

- A small star-shape or burst-shape (5-point exploded edges), filled `#EE171F` red, ~70px wide.
- Inside the burst: the slide number in Bangers, white, sentence-case (or just the integer: `07`).
- Sits in the footer-right corner. Replaces the calm grey "20" of the Evans deck.

Section dividers use a different treatment - see below.

### Footer chrome (running heads, page numbers, brand wordmark)

- **Footer band: blue paper colour** (no separate fill, just the background showing through).
- **Far-left:** Optional panel-label-style location tag (e.g. `QUEENS, NY` or `Source: McKinsey`) in Bangers ~14pt all-caps, white at 70% opacity, tracked.
- **Far-right:** Three elements:
  1. **Author name** in Inter SemiBold ~14pt, white.
  2. **`  [endash]  `** literal `[endash]` placeholder (renderer substitutes en-dash). Flanked by single spaces, Inter Regular.
  3. **Date** in Inter Regular ~14pt, white at 80% opacity.
  4. **Then the red-burst slide number** as described above, ~80px to the right of the date.
- **No hairline rules separating footer from body.** The blue-band-against-card boundary IS the separator.
- No drop shadows. No 3D bevels.

### Charts and diagrams

The comic-book deck is less data-heavy than Evans, but when charts appear:

- **Background:** White card (`#FFFFFF`).
- **Axis lines:** 1pt solid, `#0B0F2D` blue-black. Slightly heavier than Evans' hairline.
- **Axis labels:** Inter Medium ~16-18pt, blue-black.
- **Chart title:** Bangers ~24pt, blue-black, ALL CAPS. e.g. `MARKET SHARE OVER TIME`.
- **Series colours, in priority order:**
  1. **Default series:** `#0B0F2D` blue-black.
  2. **Highlighted series (the one you want the reader to look at):** `#EE171F` Spidey red.
  3. **Tertiary series:** `#1B4FE0` highlight blue OR `#9AA0B5` halftone grey.
- **Three colours max** in any chart. Two preferred.
- **Legend:** Top-left of the chart, Bangers ~12pt ALL CAPS labels with matching swatches.
- **Bar chart bars get a 1px solid blue-black border** (NOT a gradient, NOT a shadow) - reinforces the comic-panel feel.
- **Line chart lines: 3-4pt thick.** Heavier than Evans. The comic-book deck has visible line weight.
- **Source line** in the footer or as a panel-label at top-left.

### Diagrams (circles, flow arrows, panels)

When the deck steps away from charts and uses freeform diagrams:

- **Filled shapes:** Bold flat fills - `#EE171F`, `#FFE600`, `#1B4FE0`, or `#0B0F2D`. Each filled shape has a 2-3px solid blue-black border (the comic panel outline).
- **Text inside filled shapes:** Bangers ALL CAPS for short labels, Inter SemiBold for longer.
- **Arrows:** Thick chunky arrows (4-6px line weight) with comic-style triangle arrowheads. `#EE171F` for emphasis flow, blue-black for default. Slight curve acceptable.
- **No drop shadows. No 3D. No bevels.** Flat shapes only. Visual interest comes from bold colour and thick outlines.

### Ben-Day dot halftone backgrounds (the signature move)

The optional but highly recognisable Spider-Man / Lichtenstein move:

- A repeating grid of small dots (~6-8px diameter, ~14px spacing) used as a TEXTURE behind the white card.
- Dots are `#EE171F` red at 12% opacity OR `#FFE600` yellow at 15% opacity OR `#9AA0B5` halftone grey at 20% opacity.
- Use on cover slides, section dividers, and 1-2 emphasis slides. NEVER on every slide - it would dominate.
- Implementable as a CSS `radial-gradient` repeating pattern or a small embedded SVG.

### Pull-quote / quote-only slide

When you want a quote to land hard - the comic "PUNCH" moment:

- **Background:** Either full-bleed yellow (`#FFE600`) or full-bleed red (`#EE171F`).
- **Quote text:** Bangers ALL CAPS, ~60-80pt, blue-black on yellow OR white on red. NO curly quotation marks - use a giant rotated dollop-shape (or comic-style triangular quote-burst) instead.
- **Attribution:** Inter SemiBold ~22pt, sentence-case, on its own line below the quote, generous gap (~120px).
- **Optional Ben-Day-dot texture** at 15% opacity behind the quote.
- This is the loudest move in the brand. Use 1-2 times in a 20-slide deck max.

### Cover and closing slide

- **Full-bleed `#EE171F` red background.** Ben-Day dots at 15% opacity, yellow.
- **Centred title block** (vertically centred, unlike Evans which sits lower).
- **Title:** Bangers ~100-140pt, white. ALL CAPS. Slight 2-3deg italic skew for kinetic feel.
- **Optional sub-title:** Inter Medium ~24pt, white, sentence-case, sits ~40px below the title.
- **Author / date block** at the bottom-centre, Inter SemiBold ~22pt white, with `[endash]` separators.
- **Single white web-pattern element** (a corner spider web in `#FFFFFF` 1px lines) in one corner. The ONLY decoration.
- The closing slide repeats the cover exactly except the title - same bookending principle as Evans.

### Section divider slides

When transitioning between major sections:

- **Full-bleed yellow (`#FFE600`)** background. Ben-Day dots at 15% opacity, red.
- **Section number** in Bangers ALL CAPS, ~200pt, red (`#EE171F`), positioned top-left (sits like a comic-issue number).
- **Section title** in Bangers ALL CAPS, ~60pt, blue-black, sentence-aware (e.g. `CHAPTER 02: THE PIVOT`).
- A thick red horizontal line (8-12px, `#EE171F`) sits below the title.
- Used sparingly - 2-3 times in a 20-slide deck.

### Imagery

- **Sparing, but allowed.** Spider-Man brand can carry comic-panel-style illustration in a way Evans can't.
- When images appear: prefer flat-illustration / line-art over photography. If photography is needed, apply a halftone-dot overlay filter so it reads as comic-book treatment.
- **Acceptable:** comic-panel-style illustrations, simple silhouettes, schematic diagrams, product line-drawings.
- **Never:** stock photography of business meetings, generic "tech" art, cityscape skylines, AI brain art.

### Rules and dividers

- **Thick rules (2-4px) in red, yellow, or blue-black.** NOT hairlines.
- **Comic-panel borders** (2px solid blue-black) around chart/diagram cards.
- **Speed-line bursts** (8-12 lines radiating from a focal point, drawn at 2px white or red) acceptable for emphasis on cover or pull-quote slides. Use rarely.

## Mood-board paragraph

A Spider-Man-branded deliverable feels like reading a Marvel comic in 2018 - the year of *Into the Spider-Verse* - that happens to be talking about market strategy. Deep midnight blue paper sets the canvas; white cards and yellow callout panels punctuate; everything is anchored by the warm tomato red of the costume. Display headlines are big, all-caps, slightly skewed for kinetic energy. Body copy is calm humanist sans because nobody can read 30 words of all-caps. Ben-Day dot halftones provide texture without competing with content. The tone is "this content matters AND we are having fun" - confident, energetic, deliberately heritage-American-comic. It signals that the speaker doesn't take themselves too seriously while still being substantive. Read together, the moves communicate confidence-with-humour, narrative momentum, and a refusal to be boring. Designed for talks that want to wake the room up.

## Anti-patterns (NEVER do)

- No pure black (`#000000`) backgrounds. Use blue-black `#0B0F2D` - the slight blue tint is part of the identity.
- No pastel anything. The palette is saturated by design.
- No Comic Sans as titling face. It's the lazy choice and immediately reads as parody. Use Bangers or Impact - chunky but considered.
- No gradients, no glow effects, no glassmorphism, no neumorphism. Flat colour and thick outlines.
- No more than three colours in any chart. The discipline matters even inside the kinetic brand.
- No tracked all-caps eyebrows for every slide. The panel-label move is a tool, not wallpaper.
- No drop shadows on UI elements. Comic-panel borders (solid 2-3px) replace shadows entirely.
- No sentence-case headlines. The brand is ALL CAPS for titles. (Bodies remain sentence-case.)
- No edge-to-edge body content. The header-band / content-card / footer-band structure holds.
- No stock photography of business people or generic tech imagery.
- No half-finished comic-book parody elements (no random "POW!" callouts, no clip-art spiderwebs). The brand should feel CONSIDERED comic-book, not parody comic-book. Restraint matters.
- No more than ONE pull-quote slide per 15 slides. The loud moves only work because most slides aren't loud.
- No multiple yellow cards on the same slide. Yellow is a focal-point colour, not a fill.
- No animated transitions, no slide-in effects. Static, considered, kinetic-by-design - not by motion.

## Logo / wordmark

Spider-Man brand uses a small **web-pattern corner mark** as its logomark equivalent. A 6-line spider web set in a 100px square, white lines on blue paper (1.5px line weight). Sits in the bottom-left corner of the footer band on every content slide. Replaces the Evans "Benedict Evans" wordmark.

If you're applying this brand to non-Spider-Man collateral, treat it as a substitute logomark - the web sits in the same chrome position (footer-left, 80-100px) and the deck is otherwise unbranded.

## One-line palette + font summary

`Paper #0B0F2D / Cards #FFFFFF + #FFE600 / Accent 1 #EE171F (red) / Accent 2 #FFFFFF (white) / Optional #1B4FE0 + #9AA0B5`. Headlines: Bangers ALL CAPS (Impact / Bebas Neue fallback). Body: Inter Medium (Helvetica fallback). Three-band layout, comic-panel borders, optional Ben-Day-dot halftones, signature red-burst slide numbers, web-pattern corner logomark.

## Source evidence

Brand reference compiled from these primary visual artefacts on 2026-05-13:

- **Comic source:** Steve Ditko, *Amazing Fantasy #15* (1962, Marvel Comics) - original Spider-Man origin issue. Establishes the red/blue/yellow primary palette and the all-caps panel-lettering convention.
- **Film source:** Sam Raimi's *Spider-Man* trilogy (2002-2007). Establishes the saturated, comics-on-screen colour grading. Costume red sampled as approximately `#EE171F`.
- **Modern reference:** *Spider-Man: Into the Spider-Verse* (2018) and *Across the Spider-Verse* (2023). Establishes the Ben-Day-dot halftone overlay aesthetic and the "comic-book IN MOTION" graphic-design language that has become the canonical contemporary Spider-Man visual identity.
- **Type tradition:** Bangers (Google Fonts, designed by Vernon Adams) is the deck-safe substitute for the custom comic-display tradition.
- **Hex values** chosen from canonical comic-book primary triad: red `#EE171F` (Spidey red), yellow `#FFE600` (Spidey yellow), blue-black `#0B0F2D` (midnight panel paper).

Written: 2026-05-13
