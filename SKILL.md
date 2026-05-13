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
- PPTX or PDF output. Tell the user to print-to-PDF from their browser.
- Asset generation (images, charts, diagrams). The skill describes them in the HTML as placeholder boxes with the visual-notes text inside.
- Writing the slide-flow for the user. They write the flow; the skill renders it.

If the user asks for one of these, say so and suggest they start a fresh chat without this skill.

## The goal

The user types five words ("build my deck with X-brand") and gets back a single-file HTML deck that looks calmly authoritative, obeys their brand, and contains every word they wrote. That's the bar.
