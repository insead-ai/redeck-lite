# Brand template

Copy this file, fill in every section, save as `brands/<your-slug>.md`. The redeck-lite skill reads this verbatim and applies it to every slide.

The more specific you are, the more confidently the skill can apply it. Vague brands produce vague decks.

---

## Slug

`<your-brand-slug>` (no spaces, lowercase, hyphens only - this is what users type to invoke it)

## Mood and reference

Two or three reference points. Real ones. *"Calm authoritative analyst, like Benedict Evans's blog"*, or *"warm editorial, like FT Weekend's How To Spend It"*, or *"clean Swiss minimalism, like Apple support docs"*.

## Palette

| Role | Hex code | Notes |
|---|---|---|
| Paper (background) | `#XXXXXX` | The dominant non-content colour |
| Ink (primary text) | `#XXXXXX` | Body copy, headings |
| Ink-soft (secondary) | `#XXXXXX` | Eyebrows, captions, footers |
| Accent | `#XXXXXX` | Used SPARINGLY for emphasis - never decoration |

Optional fifth colour for a chart palette or secondary accent. Keep total accent uses to one per slide.

## Type system

**Primary serif (or display sans):** `<font-family>, fallback1, fallback2, serif`. Use for headlines and body copy.

**Secondary sans (or mono):** `<font-family>, fallback1, fallback2, sans-serif`. Use for eyebrows, footers, labels.

**Weight discipline:** any weight rules. Example: *"Georgia regular only - never bold. Helvetica SemiBold for eyebrows only."*

## Layout principles

Three or four principles the skill must obey. Examples:

- Three-band layout: header band, white card, footer band
- Hairline rules at 0.5pt for separators
- Generous left margin (~10-12% of canvas) for body content
- Numerals hang in the left gutter, never inline

## Anti-patterns

Things the skill must NEVER do under this brand. Examples:

- No eyebrows (uppercase tracked labels)
- No drop shadows, no gradients (except as an explicit named move)
- No title case - sentence case throughout
- No icons or emoji
- No more than two type sizes per slide

## Closing-line pattern

Many brands have a signature closing-line style on each slide. Example: *"Italic Georgia, ~22pt, charcoal, sits ~40px below the body card. One sentence. Often understated."*

If your brand has no closing-line convention, write *"None"*.

## Footer chrome

What appears in the footer band on every slide. Example: *"Three-column: left = source citation, centre = slide section, right = author name [endash] date [endash] page number."*

The `[endash]` token is a hook-safe placeholder. The renderer substitutes it for an actual en-dash at build time.

## Example slide (worked)

Paste one rendered slide HTML or describe a real one in detail. This gives the skill a concrete reference to match. Example:

> *Header band, pale stone background, title in Messina Modern Regular ~28pt charcoal. White card with 3-line task spec, single Evans-red underline on the operative word. Footer band with source-left, page-right. Three filled charcoal dots bottom-left for cluster progress, first dot red.*
