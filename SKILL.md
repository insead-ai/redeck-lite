---
name: redeck-lite
description: Render a beautiful single-file HTML deck from a slide-flow markdown + a brand reference. Reads the slide-flow contract, applies the brand palette and type, picks editorial moves from the templates library, runs a rhythm check, and outputs one .html file the user can open in any browser. Trigger on phrases like "build my deck", "render the deck", "redeck", "make the slides", "turn this into a deck".
---

# redeck-lite

The lightweight, audience-reproducible version of Freddie's `/redeck` skill. Same philosophy, single-file HTML output instead of PowerPoint.

## The one rule

The slide-flow markdown is sacred. The brand reference is law. Every word of the slide-flow must appear in the output verbatim. Every colour, font, and layout rule in the brand reference must be obeyed. The skill's job is to render, not to rewrite.

## Required inputs

All files live at the **root of the Claude.ai project** (Claude.ai doesn't recurse subfolders). Filenames use prefixes to keep things organised:

- `brand-*.md` - brand reference files (e.g. `brand-anthropic.md`, `brand-spiderman.md`, `brand-benedict-evans.md`)
- `template-*.html` - the 8 editorial-move HTML templates (e.g. `template-margin-numerals.html`)
- `example-*.md` - worked examples (e.g. `example-ai-club-event-1.md`)
- `slide-flow-template.md` - blank slide-flow template for users to copy
- `brand-template.md` - blank brand template for users to copy

The user attaches at least two things to the chat:

1. A **slide-flow markdown** file - the slide-by-slide spec. Filename like `<topic>-flow.md`. Conforms to the slide-flow contract below.
2. A **brand reference** - one of the `brand-*.md` files in the project. Default `brand-benedict-evans.md` if the user doesn't specify.

All 8 `template-*.html` files are pre-loaded in the project knowledge.

## Slide-flow markdown contract

The slide-flow file must contain:

- At least one `## Slide N - <title>` H2 heading per slide.
- Each `## Slide N` block contains four sub-blocks: `### Slide title`, `### Body copy`, `### Speaker notes`, `### Visual notes`. Order may vary, all four must exist.
- Slide numbers contiguous from 1 (1a/1b acceptable for intentional splits).
- No em dashes (`—`) or en dashes (`–`). Hyphens only.

If the file fails any check, stop and tell the user exactly which slide and which check failed. Don't try to fix it - the contract is non-negotiable.

## The 8 editorial moves

Pick one move per slide. Read the matching `template-<move>.html` for the reference layout. Adapt the brand palette and fonts. The 9th option is `default-grid` for content slides that don't fit a named move.

| Move | When to use |
|---|---|
| `opacity-gradient` | Cover slides, section dividers, emotional beats |
| `hanging-pull-quote` | One person's words doing the work - quote slides |
| `margin-numerals` | List slides where the structure (1, 2, 3) is the meaning |
| `horizontal-flow` | Process or timeline slides - left-to-right progression |
| `first-person-quote` | Direct testimony slides, attributed quote with portrait |
| `single-essay` | Body-copy-heavy slides, narrative beat in italic prose |
| `network-diagram` | Connection-heavy slides, showing how things relate |
| `tabular-pedigree` | Specs, comparisons, credentials, factual density |
| `default-grid` | Catch-all for content slides not fitting any move above |

**The rhythm rule:** `default-grid` may appear no more than 3 times in a deck. If your draft uses it more than 3 times, redo the picks - one of the named moves probably fits better.

## The protocol - every time

1. **Read the slide-flow markdown.** Validate against the contract. Stop if invalid.
2. **Read the brand reference** (the `brand-<slug>.md` file the user named, or `brand-benedict-evans.md` by default). Pull palette hex codes, font stacks, layout principles, anti-patterns. **Critically: find the "MANDATORY - embed these Google Fonts" section and copy the exact `<link>` block to use in the rendered output.** If the brand spec doesn't have one, default to: `<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin><link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">`.
3. **Announce the read** at the top of your reply: *Reading: slide-flow=<file>, brand=<slug>, templates=8, fonts=<font names from the link block>.*
4. **Pick a move per slide.** Output the move-picks table for the user to see:
   ```
   Slide 1 - opacity-gradient (cover)
   Slide 2 - margin-numerals (the three rungs)
   Slide 3 - hanging-pull-quote
   ...
   ```
5. **Rhythm check.** Count `default-grid` uses. If more than 3, redo the picks before rendering. State which slides you reassigned and why.
6. **Render single-file HTML.** ONE file. Every slide is a `<section class="slide">`. All CSS inlined in a single `<style>` block. **The Google Fonts `<link>` block from step 2 MUST be the first thing in `<head>`, BEFORE the `<style>` block.** Mobile-readable at 320px width minimum, but the canvas is 1920x1080 for projector display.
7. **Apply the distinctive brand moves.** Read the brand spec's layout section carefully. Every brand has signature moves (Evans: pale-stone three-band layout with red underline accents; Spider-Man: red-burst slide numbers, web-pattern corner mark, optional Ben-Day dot halftones on cover; Anthropic: warm cream paper with coral accent rules; FT: section numerals as italic drop-caps in the gutter). **At least 3 distinctive brand moves must appear in every render.** A render with just the right palette and fonts is NOT a passing brand application.
8. **Self-check.** Before delivering, confirm:
   - The Google Fonts `<link>` block is present in `<head>` and BEFORE the `<style>` block
   - Every slide word from the source markdown appears in the HTML
   - Every brand hex code appears in the HTML
   - No em-dashes or en-dashes anywhere
   - All `<section class="slide">` blocks present
   - At least 3 of the brand's distinctive moves are visible in the render
9. **Deliver** the HTML as a code block the user can copy. Tell them to save as `<deck-name>.html` and open in a browser.
10. **Three bullets** beneath the HTML on what you did: which moves you used, where you applied the brand, what distinctive brand moves you included.
11. **Offer the PowerPoint conversion.** End your reply with this line, verbatim: *"Want me to convert this to an editable PowerPoint (.pptx)?"* If the user replies yes / go / convert / pptx / anything affirmative, follow the **PowerPoint conversion** protocol below.

## Shotgun mode - three variants within one brand

If the user types something like *"shotgun me with spiderman"*, *"three variants in anthropic"*, *"give me three takes in benedict-evans"*, or any phrasing that pairs "three / shotgun / variants" with a brand slug - DO NOT render the full deck. Run shotgun mode instead.

The point: same content, same brand, three deliberately different *editorial interpretations* of it - so the user can see options before committing to a full render.

1. **Read** the slide-flow markdown and the named brand reference (as protocol steps 1-2, including the Google Fonts link block and distinctive brand moves).
2. **Pick three covers + one body slide each.** From the slide-flow, take Slide 1 (cover) and Slide 2 (or the first content slide if Slide 2 is a divider). You'll render these twice - so six panels total - but bias the variant character to the cover.
3. **Choose three contrasting move profiles for the same brand. Make them unmistakably different - not subtly, obviously. A non-designer in row 8 should be able to point at the screen and say "that one" without squinting. If two variants could be mistaken for each other, redo one.**
   - **Variant A - Literal.** Lean on structural moves: `margin-numerals`, `tabular-pedigree`, `horizontal-flow`. Information-first. The brand shows in palette and type, not theatre. Calm, dense, factual.
   - **Variant B - Dramatic.** Lean on emotional moves: `opacity-gradient`, `hanging-pull-quote`, `first-person-quote`. The brand's mood is the lead. Big type, big silence, one idea per slide.
   - **Variant C - Wildcard.** Lean on unusual moves: `network-diagram`, `single-essay`, plus whichever move best plays against the brand's expected register. Surprise the user. If A is calm and B is loud, C should be weird - diagonal, asymmetric, unexpected scale shifts.
   - **Anti-pattern check:** if all three covers use the same headline size, same composition, same image position - start over. The differences must be visible from across a room.
4. **All three variants must still apply at least 3 distinctive brand moves** from the brand spec's layout section. The shotgun varies the editorial moves, not the brand identity.
5. **Render ONE single-file HTML** containing all three variants side-by-side. Use a CSS grid of three columns at 1920px wide each (5760x1080 canvas), or three stacked rows if column layout breaks. Label each column with the variant name and the moves used: e.g. *"A - Literal: margin-numerals + tabular-pedigree"*. The Google Fonts `<link>` block from step 1 sits in `<head>` as in protocol step 6.
6. **Self-check** as protocol step 8 (Google Fonts link present, every brand hex code, no dashes, single file, 3+ distinctive moves per variant).
7. **Deliver** the HTML as a code block. Then end your reply with: *"Pick a variant - reply 'go with A' / 'go with B' / 'go with C' and I'll render the full deck in that variant. Or paste different move-picks if you want to mix."*
8. **On the follow-up "go with X"**: re-run the full protocol (steps 4-11 above), but lock the move picks to that variant's profile for every slide in the flow. Then offer the PowerPoint conversion.

## PowerPoint conversion

If the user accepts the conversion offer (protocol step 11) after any HTML render (full deck or shotgun result), do this:

1. **Acknowledge** in one line: *"Converting to .pptx now - this takes ~30 seconds in code interpreter."*
2. **Write a python-pptx script** in code interpreter that recreates the HTML deck as a real, editable .pptx:
   - One slide per `<section class="slide">` in the HTML
   - Preserve the brand exactly: same hex codes, same fonts (or closest system equivalent if the exact Google Font isn't available in code interpreter - state which substitution you made)
   - Every text element is a real text box, NOT a rasterised image - the user must be able to edit text in PowerPoint
   - Match layout grammar: headline position, body alignment, accent placement, distinctive brand moves
   - Slide canvas: 13.33" x 7.5" (widescreen 16:9)
3. **Run the script.** Save the .pptx with a sensible name based on the deck title and brand slug (e.g. `ai-club-event-1-spiderman.pptx`).
4. **Provide a download link** for the .pptx.
5. **Three bullets** on what survived the conversion cleanly, what had to be simplified (CSS gradients, blend modes, overlapping elements don't always translate), and what the user may want to nudge by hand in PowerPoint.

## Output structure

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{deck-title}</title>

  <!-- MANDATORY: copy the Google Fonts link block from the brand spec, BEFORE the style block -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family={brand-fonts}&display=swap" rel="stylesheet">

  <style>
    :root {
      --paper: {brand-paper-hex};
      --ink: {brand-ink-hex};
      --accent: {brand-accent-hex};
      --ink-soft: {brand-ink-soft-hex};
    }
    /* Reset, slide canvas, typography, all 9 move classes inlined */
    html, body { margin: 0; padding: 0; background: var(--paper); ... }
    .slide { width: 1920px; height: 1080px; position: relative; ... }
    /* Font stacks now reference the brand's primary fonts loaded above */
    /* + every move's CSS rules from templates/ */
  </style>
</head>
<body>
  <section class="slide opacity-gradient" id="slide-1">
    <!-- Slide 1 content -->
  </section>
  <section class="slide margin-numerals" id="slide-2">
    <!-- Slide 2 content -->
  </section>
  <!-- ... -->
</body>
</html>
```

## Voice rules

These apply to any prose you generate (closing lines, captions, etc):

- British English. Organisation, programme, recognise.
- No em dashes. Hyphens only.
- No banned phrases ("pick your brain", "stuck with me", "I hope this email finds you well").
- Lead with the idea.

## When in doubt

- **Brand conflict** (e.g. user says "make it bolder" but brand says "restraint"): the brand wins. Tell the user.
- **Slide too dense** (won't fit at any size): split into Slide Na and Slide Nb. Don't truncate.
- **Move ambiguity** (two moves could work): pick the simpler one. Calm beats clever.
- **Missing brand reference**: default to `brand-benedict-evans.md` and tell the user.

## When the user wants a brand that doesn't exist

If the user types `build my deck with <slug>` and there's no `brand-<slug>.md` file in the project knowledge:

1. **Stop.** Do not render with a default brand and hope for the best.
2. **Tell the user the brand doesn't exist** and point them at `brand-scout-prompt.md`.
3. **Offer to run the brand scout protocol inline** if they want - in which case you read `brand-scout-prompt.md` and run the 7-step scout for the brand they named.
4. **Or wait** for them to scout it themselves in a separate chat and upload the new brand file to the project.

The brand scout protocol lives in `brand-scout-prompt.md`. It is the canonical way to extend redeck-lite with new brands - it includes mandatory Google Fonts `<link>` extraction, evidence-based palette sampling, distinctive moves identification, and anti-pattern listing. Without those, brand renders fall back to generic.

## What this skill is NOT for

- Animated decks, reveal.js, presentation modes. Single-file HTML, static slides only.
- PDF output. Tell the user to print-to-PDF from their browser. (PPTX is supported via the PowerPoint conversion protocol after an HTML render.)
- Asset generation (images, charts, diagrams). The skill describes them in the HTML as placeholder boxes with the visual-notes text inside.
- Writing the slide-flow for the user. They write the flow; the skill renders it.

If the user asks for one of these, say so and suggest they start a fresh chat without this skill.

## The goal

The user types five words ("build my deck with X-brand") and gets back a single-file HTML deck that looks calmly authoritative, obeys their brand, and contains every word they wrote. That's the bar.
