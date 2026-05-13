# Slide flow template

Copy this file, fill in every slide, save as `<your-deck-name>-flow.md`. The redeck-lite skill reads this verbatim and renders one HTML deck.

## The contract

Every slide is one `## Slide N - Title` H2 block, containing exactly four sub-blocks:

- `### Slide title` - the title that appears on the slide
- `### Body copy` - everything that appears on the slide (title, standfirst, body, closing line, footer)
- `### Speaker notes` - what you say over the slide. Not rendered. Ignored by the renderer.
- `### Visual notes` - layout, brand application, mood. Tells the renderer which editorial move to pick.

Slide numbers are contiguous from 1. Use 1a / 1b for intentional splits.

No em dashes (`—`). No en dashes (`–`). Hyphens only. The skill greps for both and refuses to render if it finds any.

---

## Slide 1 - Cover

### Slide title

Same task. Three prompts. Watch what setup does.

### Body copy

**Title:** *Same task. Three prompts. Watch what setup does.*

**Standfirst:** *Three live builds. Six minutes. The point of the next six minutes.*

**Footer (right):** `Freddie Chambers  [endash]  May 2026    01`

### Speaker notes

~30 sec. Audience-orienting slide before the live builds. Read the standfirst calmly. The room needs to know what's coming: three builds, not two. Don't reveal the architecture yet.

### Visual notes

**Move: opacity-gradient.** Cover-slide treatment. Header band with title + standfirst. Largely empty white card with a single live-demo marker bottom-centre: three filled dots, first one accent-red, others charcoal. A small pulse animation on the red dot signals "live."

---

## Slide 2 - Example body slide

### Slide title

Why this matters.

### Body copy

**Title:** *Why this matters.*

**Standfirst:** *The unmemorable middle of most decks. The body slide.*

**Body:** Three short lines, stacked:

- **Point 1:** What you're claiming.
- **Point 2:** Why it's true.
- **Point 3:** What it means for the room.

**Closing line:** *That's the shape of every good body slide.*

**Footer (right):** `Freddie Chambers  [endash]  May 2026    02`

### Speaker notes

~45 sec. Body slides do the work. Read them at half-speed; the audience needs to scan each line before you move on.

### Visual notes

**Move: margin-numerals.** Three-line stack with numerals (1, 2, 3) hanging in the left gutter, body copy indented to the right. Single accent-red underline on the operative word of the closing line.

---

## Slide 3 - Quote / single-voice slide

### Slide title

The one person who said it best.

### Body copy

**Title:** *The one person who said it best.*

**Pull quote (italic, ~32pt):**

> *"Lazy prompt, lazy answer. Detailed prompt, brilliant answer. Treat it like a smart intern who's just started."*

**Attribution (small, mid-grey):** Ollie Ayton, AI for Friends setup guide, 11 May 2026.

**Footer (right):** `Freddie Chambers  [endash]  May 2026    03`

### Speaker notes

~30 sec. Read the quote slowly. Don't paraphrase it afterwards - let it sit.

### Visual notes

**Move: hanging-pull-quote.** Quote hangs left with an open quotation mark in the gutter. Italic serif throughout. Attribution sits beneath, much smaller, no accent colour. No body copy beneath the attribution.

---

(Add as many slides as you need. The skill renders all of them into one HTML file.)
