# Brand Scout Prompt

Use this prompt when you want to build a deck in a brand that doesn't already have a `brand-<slug>.md` file in this project. Claude will research the brand online, study its visual language, and produce a complete brand spec the rest of redeck-lite can use.

## How to use this

1. **Inside your redeck-lite Claude.ai project**, start a new chat.
2. **Attach 2-3 reference images if you have them** (see the "Helpful images" list below). If you don't, web search alone works too.
3. **Copy everything between the two `===` markers below** into the chat.
4. **Replace `[BRAND NAME]`** with the brand you want (e.g. *Apple*, *Wes Anderson*, *Granola the app*, *Linear*, *Lex Fridman podcast*).
5. **Hit send.** Claude will run a 6-step scout and produce a new `brand-<slug>.md` file.
6. **Copy the file Claude outputs**, save it to the project as `brand-<slug>.md`, and upload it back to the project's Files panel.
7. **Now use it.** Type `build my deck with <slug>` and your slide-flow will render in the new brand.

### Helpful images (optional but recommended)

Attaching reference images doubles the quality of the scout. The three that help most:

1. The brand's **logo or wordmark** (high-res, on its native background)
2. A **homepage or hero screenshot** (so Claude sees the live layout language)
3. A **deck slide, PDF page, or printed-piece screenshot** (so Claude sees how the brand sits in a content context, not just a marketing one)

If you can attach all three, do it. If you have two, attach two. If you have none, web search will get you 70% of the way - just paste the prompt and let Claude search.

---

## The prompt - copy from here

===

I want you to write a complete brand reference file for **[BRAND NAME]** that I can use in my redeck-lite Claude.ai project to render decks in this brand.

The file must match the structure of the existing `brand-template.md` and `brand-anthropic.md` / `brand-spiderman.md` / `brand-benedict-evans.md` files in this project's knowledge. Read those first to see the shape and depth I need.

Use web search (and reference images if I've attached any) to scout the brand from the ground up. Do NOT rely on memory or training data alone - actively search, cite URLs, sample evidence. The whole point of this scout is fresh, accurate, verifiable detail.

Follow this 6-step protocol exactly. Do not skip any step. Each step has explicit evidence requirements.

---

## Step 1 - Mood paragraph

In 60-80 words, describe the brand's overall emotional register and visual mood. What does it feel like to land on the brand's site or open a piece of their content? Use evocative language. Ground it in 2-3 specific visual signals (e.g. "warm cream paper with one warm-tomato accent", "midnight blue paired with saturated red and ben-day-dot halftones", "ultra-thin sans-serif with generous whitespace").

Avoid generic phrases like "clean and modern" or "bold and innovative" - those describe nothing. Be specific.

---

## Step 2 - Palette (3 to 5 hex codes, evidence-based)

Find 3-5 hex values by ACTIVELY SAMPLING pixels from official brand screenshots or live sites - not by guessing from memory.

For each colour, output:
- **Role** (paper / background, ink / primary text, ink-soft / secondary text, accent, secondary accent)
- **Hex value** (6 digits)
- **Name** (the brand's own name for it if known - e.g. "Anthropic coral", "Spidey red", "Evans red")
- **A one-line note on what this colour does in the brand and why it matters**
- **Source: the URL or attached image you sampled the pixel from**

Sample at least 2 different screenshots so you can cross-check. If the brand publishes an official design system or brand guidelines page, use that first. If not, sample from the homepage hero and one content/article page.

Flag any source disagreements (e.g. "the brand guidelines say #D97757, but their homepage button is rendering as #CC785C - I went with the brand guidelines value as the canonical one").

---

## Step 3 - Fonts (web-safe, with Google Fonts mapping and the MANDATORY link block)

Find the brand's primary headline font and primary body font by inspecting their live site (right-click → Inspect → Computed → font-family) or reading their type / design system documentation.

For each font, output:
- **Brand-canonical name** (e.g. "Tiempos Text", "Styrene B", "Halyard Display")
- **Whether it's licensed/proprietary or freely available**
- **The closest free Google Fonts substitute** (be specific - "Lora" not "a serif")
- **PowerPoint-safe fallback** (must be a font that ships on every Mac and Windows machine)
- **Full CSS stack** in order of preference, ending with `serif` or `sans-serif`

Then output the **MANDATORY Google Fonts `<link>` block** that must be embedded in every HTML render of this brand. Format:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=<Font+One>:wght@<weights>&family=<Font+Two>:wght@<weights>&display=swap" rel="stylesheet">
```

Construct the URL with the actual fonts and weights this brand needs. This is the load-bearing block - without it, the deck renders in Helvetica and looks generic. The redeck-lite SKILL.md requires this block in every render under this brand.

---

## Step 4 - Layout language

Look at 2-3 specific pages on the brand's live site (or their reference deck if you can find one). Describe:

- **Canvas dimensions and orientation** (assume 16:9, 1920x1080 unless the brand is specifically vertical)
- **Grid structure** - how many columns? Is it a 12-column grid? A 3-band layout (header / content / footer)? Full-bleed cards?
- **Margin treatment** - generous and asymmetric? Tight? Centred? What % of the canvas is empty by design?
- **Header band approach** - is there one? What sits in it (eyebrow, title, standfirst)?
- **Footer band approach** - is there one? What sits in it (page number, brand line, source citation)?
- **Title and standfirst placement** - top-left? Centred? With a rule between them?
- **Section dividers** - full-bleed coloured slides? Numbered chapter pages? Hairline rules?

Cite the specific page URL(s) you studied. Describe what you saw, not what you'd expect.

---

## Step 5 - Distinctive moves (THE LOAD-BEARING SECTION)

Identify the 2-3 visual moves that make this brand recognisable in one second. These are the moves that make the brand THIS brand and not just generic-good-design.

Examples for calibration:
- **Benedict Evans:** the three-band pale-stone-grey-on-grey-on-grey layout + the single Evans-red accent per slide + slab-serif headlines in pure sentence case
- **Apple:** ultra-thin sans-serif at large sizes + generous whitespace (60%+ empty) + single hero product image, dead-centred
- **Wes Anderson:** symmetrical compositions + pastel palette with one saturated accent + Futura type + decorative borders + centred text alignment
- **Bloomberg Terminal:** black background + orange data + monospace type + dense rows + no whitespace
- **Linear:** subtle dark gradients + gradient text + geometric brand mark + technical precision
- **Spider-Man:** comic-book primary triad (red/blue-black/yellow) + Ben-Day dot halftones + comic-burst slide numbers + web-pattern corner mark

Your brand's distinctive moves should be at this level of specificity. Vague answers ("clean typography", "good use of colour", "consistent layout") do not pass. Force yourself to find the 2-3 things that would scream "this brand" if you saw them with no logo.

---

## Step 6 - Anti-patterns (what would feel WRONG under this brand)

List 6-8 things that would feel deeply, viscerally wrong under this brand. Things a junior designer might do that would break the identity.

Examples:
- **Benedict Evans anti-patterns:** pure black text (use charcoal); pure white backgrounds (use pale stone); multiple accent colours; tracked all-caps eyebrows; drop shadows
- **Spider-Man anti-patterns:** Comic Sans (lazy parody choice); pastels; gradients; sentence-case headlines; stock photography of business people
- **Apple anti-patterns:** drop shadows; multiple type sizes per page; centred text on body; ornamental dividers; saturated brand colours beyond white/black

Be specific. These anti-patterns will tell the renderer what to avoid.

---

## Step 7 - Source evidence

At the end of the file, include a "Source evidence" section listing every URL and screenshot you used. Format:

```
## Source evidence

Brand reference compiled from these primary artefacts on YYYY-MM-DD:

- **Live site:** [URL] - palette sampled from hero / homepage / etc
- **Brand guidelines page:** [URL] (if available)
- **Reference image attached:** [filename] - logo / homepage screenshot
- **Type tradition:** [Foundry name + URL if available]
- **Other sources:** any case studies, design system pages, or analyses you read
```

If you sampled hex values from screenshots, name which screenshot which hex came from.

---

## Output format

Once all 7 steps are complete, output the entire brand spec as a single markdown file, formatted exactly like `brand-anthropic.md` or `brand-spiderman.md` already in this project.

The file should be ~150-220 lines. Save it as `brand-<slug>.md` where `<slug>` is the brand name in lowercase with hyphens for spaces (e.g. `brand-wes-anderson.md`, `brand-granola.md`, `brand-lex-fridman.md`).

After outputting the file, tell me to:
1. Copy the file contents
2. Save them as a `.md` file on my desktop
3. Upload to the project's Files panel
4. Then I can use it by typing `build my deck with <slug>`

===

## End of prompt - copy up to here

---

## Worked example - what a good scout produces

To give you a sense of the depth I'm asking for, here's what a Wes Anderson scout might output (abbreviated):

> **Slug:** wes-anderson
>
> **Mood:** Symmetrical, slightly nostalgic, pastel-saturated. A Wes Anderson piece feels like a vintage children's book illustrated in 2014. Centred composition. Decorative borders. Lower-case Futura titles. Pinks, mustards, robin's-egg blues. Reads as careful, considered, slightly fey.
>
> **Palette:**
> - Paper: `#F4E8D6` (vintage cream) - sampled from "The Grand Budapest Hotel" title cards
> - Ink: `#3D2914` (warm dark brown) - sampled from the chapter cards in "Moonrise Kingdom"
> - Accent: `#E68A8C` (Mendl's pink) - the signature confectionery pink, sampled from the patisserie boxes in Budapest
> - Secondary: `#7CA9C9` (robin's egg blue) - the uniforms in The French Dispatch
> - Tertiary: `#D4A574` (mustard ochre) - the lobby boy waistcoats in Budapest
>
> **Fonts:**
> - Headline: Futura PT Bold (proprietary). Google substitute: Jost (free). Stack: `"Futura", "Futura PT", "Jost", "Avenir Next", Avenir, sans-serif`
> - Body: Adobe Caslon Pro (proprietary). Google substitute: Cormorant Garamond. Stack: `"Adobe Caslon Pro", "Cormorant Garamond", Garamond, Georgia, serif`
> - MANDATORY link: `<link href="https://fonts.googleapis.com/css2?family=Jost:wght@400;500;700&family=Cormorant+Garamond:wght@400;500;600&display=swap" rel="stylesheet">`
>
> **Layout language:**
> - Centred everything. Cover slides have centred title block, centred subtitle, centred author block.
> - Decorative double-rule borders on cover slides.
> - Section dividers use a full-bleed pastel colour with a single centred chapter card overlaid.
> - Generous whitespace - ~50% empty.
>
> **Distinctive moves:**
> 1. Decorative ornamental hairline borders on every slide - 1px solid in the accent colour, 24px inset from edge.
> 2. Centred composition with sentence-case lower-case titles - never title case, never left-aligned for cover.
> 3. Chapter cards - "Chapter Three: The Pivot" set in Futura, centred, with a thin double rule above and below.
>
> **Anti-patterns:**
> - No sans-serif body (must be serif for body)
> - No left-aligned cover titles
> - No saturated reds or pure blacks
> - No drop shadows, no gradients
> - No modern-feeling layouts (no full-bleed photography, no minimalist whitespace gridding)
> - No mixed case headlines - sentence case lower only
> - No chunky display type - Futura is light and even
> - No more than 3 accent colours per slide

That's the depth. ~150-220 lines total.

---

## Tips for the audience

- **Pick a brand with a strong visual identity.** Apple, Wes Anderson, Bloomberg Terminal, Linear, Lex Fridman podcast, Granola, your favourite restaurant brand - all great. Generic SaaS brands ("modern, clean, professional") produce generic scouts.
- **Pick a brand that exists.** Scouting "my startup that doesn't have a brand yet" doesn't work - Claude has nothing to research. Use this prompt to scout EXISTING brands, then adapt the scout for your own taste.
- **Always attach reference images if you have them.** Even one logo screenshot dramatically improves the palette accuracy.
- **Run the scout in a fresh chat in the redeck-lite project.** That way Claude has the project knowledge (brand templates, existing brand examples) AND a clean working context.
- **Iterate the brand file after scout.** Read what Claude produced. If a hex code looks off, tell it to re-sample. If a font choice feels wrong, swap it. The first scout is 80% there - the last 20% is human taste.
