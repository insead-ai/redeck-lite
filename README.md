# redeck-lite

Build a beautiful, editable, single-file HTML deck from a markdown spec + a brand reference. Built for Claude.ai Projects.

## Setup (90 seconds)

1. Open Claude.ai. Click **Projects** in the sidebar.
2. Click **New project**. Name it `redeck-lite`. Paste this into the description: *"Render single-file HTML decks from slide-flow markdown + brand reference. Read SKILL.md before doing anything."*
3. Click **Add files** in the project. Drag every file in this folder in - all 19 files sit at the root, no subfolders (Claude.ai doesn't recurse into them).
4. Open the project. You're done.

## Four things this project can do

1. **Render a deck in an existing brand.** Type *"build my deck with anthropic"* (or `benedict-evans`, `ft-op-ed`, `oma`, `spiderman`).
2. **Scout a NEW brand from the open web.** Open `brand-scout-prompt.md`, paste it, give it a brand name (Apple, Wes Anderson, Lex Fridman, etc). Claude researches and writes a new brand spec for you.
3. **Render your own slide flow.** Write a markdown slide flow following `slide-flow-template.md`, attach it, render.
4. **Build a brand from scratch.** Open `brand-template.md`, fill in your palette, fonts, layout rules manually.

## Use it (5 words)

Inside the redeck-lite project, type:

```
build my deck with benedict-evans
```

Or with any of the 5 brands:

```
build my deck with anthropic
build my deck with ft-op-ed
build my deck with oma
build my deck with spiderman
```

Claude reads SKILL.md, picks an editorial move per slide, applies the brand, runs a rhythm check, and renders single-file HTML. Copy the HTML, save as `<your-deck>.html`, open in any browser.

## What's in the folder

Everything sits at the root - no subfolders.

| File | What it is |
|---|---|
| `README.md` | This file |
| `SKILL.md` | The protocol Claude reads to render decks |
| `slide-flow-template.md` | Blank slide-flow template - copy this when writing your own deck |
| `brand-template.md` | Blank brand template - copy this when writing your own brand |
| `brand-scout-prompt.md` | **The prompt that researches any brand online and produces a new brand spec.** Open this when you want a brand that doesn't already exist in the project. |
| `brand-anthropic.md` | Anthropic brand spec |
| `brand-benedict-evans.md` | Benedict Evans brand spec (the default) |
| `brand-ft-op-ed.md` | FT Op-Ed brand spec |
| `brand-oma.md` | OMA / Rem Koolhaas brand spec |
| `brand-spiderman.md` | Spider-Man brand spec |
| `template-first-person-quote.html` | Editorial move: attributed testimony with portrait |
| `template-hanging-pull-quote.html` | Editorial move: one person's words doing the work |
| `template-horizontal-flow.html` | Editorial move: process / timeline progression |
| `template-margin-numerals.html` | Editorial move: list slides where structure is meaning |
| `template-network-diagram.html` | Editorial move: connection / relationship slides |
| `template-opacity-gradient.html` | Editorial move: cover slides, dividers, emotional beats |
| `template-single-essay.html` | Editorial move: body-copy-heavy narrative beats |
| `template-tabular-pedigree.html` | Editorial move: specs, comparisons, credentials |
| `example-ai-club-event-1.md` | Worked example: full slide-flow from a 75-min keynote |

## To use your own slide flow

1. Open `slide-flow-template.md`. Read the contract.
2. Write your deck flow following the contract: `## Slide N - Title` + 4 sub-blocks per slide (`### Slide title`, `### Body copy`, `### Speaker notes`, `### Visual notes`).
3. Attach your flow file to a chat inside the redeck-lite project.
4. Type: *"build my deck with benedict-evans"* (or any brand). Claude reads your flow + the brand + the templates and renders.

## To add your own brand - two options

### Option A - scout an EXISTING brand automatically (recommended)

The project includes a `brand-scout-prompt.md` file. This is a carefully-crafted prompt that makes Claude research any brand online and produce a complete brand spec in 2 minutes. Examples that work: Apple, Wes Anderson, Granola, Linear, Bloomberg Terminal, Lex Fridman podcast, your favourite restaurant brand.

1. Open `brand-scout-prompt.md`. Read the "How to use this" section at the top.
2. In a fresh chat inside the redeck-lite project, optionally attach 2-3 reference images (logo + homepage screenshot + a deck slide if you have one).
3. Copy the prompt between the `===` markers, paste it in, replace `[BRAND NAME]` with the brand you want.
4. Hit send. Claude runs a 7-step scout, produces a ~200-line brand spec.
5. Save the output as `brand-<slug>.md`, upload to the project Files panel.
6. Use it: *"build my deck with <slug>"*.

### Option B - write a brand spec manually

For brands you know intimately and want to write yourself (your own company brand, a personal aesthetic):

1. Open `brand-template.md`. Read the contract.
2. Fill it in with your palette, type system, layout rules, anti-patterns.
3. Make sure to include the mandatory Google Fonts `<link>` block in the fonts section (see any of the existing brand files for the format).
4. Save as `brand-<your-brand-slug>.md`.
5. Add the file to the project.
6. Use it: *"build my deck with <your-brand-slug>"*.

## The 8 editorial moves

The skill picks from these 8 named layouts per slide. Each has a reference template (`template-<name>.html`). The 9th option is `default-grid` (catch-all). The rhythm rule: `default-grid` appears max 3 times per deck.

- `opacity-gradient` - cover slides, dividers, emotional beats
- `hanging-pull-quote` - one person's words doing the work
- `margin-numerals` - list slides where structure is meaning
- `horizontal-flow` - process / timeline progression
- `first-person-quote` - attributed testimony with portrait
- `single-essay` - body-copy-heavy narrative beats
- `network-diagram` - connection / relationship slides
- `tabular-pedigree` - specs, comparisons, credentials

## Built on

Freddie Chambers' `/redeck` Claude Code skill - same architecture, same 8 moves, same brand-cache philosophy. The Claude Code version outputs PowerPoint via subprocess Python. This version outputs HTML you can open anywhere.
