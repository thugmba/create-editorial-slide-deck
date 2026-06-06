# Slide Deck Style Guide

This guide recreates the visual language of `deck.html`: a formal academic-editorial presentation with warm paper surfaces, Tunghai crimson, restrained gold accents, large serif headlines, and highly structured information layouts.

## 1. Design Character

The deck should feel:

- Academic, institutional, and premium
- Editorial rather than corporate-template driven
- Warm and tactile, not bright white or digitally sterile
- Data-literate, with prominent figures and clear citations
- Restrained: decoration supports hierarchy instead of competing with content
- Use English only

The primary visual contrast is **cream paper + dark ink**, punctuated by **crimson fields** and small **gold details**. Use serif type for ideas and emphasis; use condensed sans-serif type for navigation, labels, and explanatory copy.

## 2. Canvas and Grid

- Canvas: `1920 × 1080`, 16:9
- Standard slide padding: `100px 100px 80px`
- Top chrome position: `40px` from top, `100px` from left and right
- Bottom chrome position: `36px` from bottom, `100px` from left and right
- Typical major column gap: `80–100px`
- Typical internal card gap: `32–40px`
- Content should remain inside the 100px side margins, except full-bleed color fields.

Use CSS Grid for primary composition. Common ratios:

```css
/* Balanced editorial split */
grid-template-columns: 1fr 1.2fr;

/* Week opener */
grid-template-columns: 1.2fr 1fr;

/* Framework slide */
grid-template-columns: 0.85fr 1.4fr;

/* Cover */
grid-template-columns: 1.4fr 1fr;
```

Avoid centered content for ordinary slides. The style is left-aligned and grid-led.

## 3. Color System

```css
:root {
  --crimson-900: #6E0E1F;
  --crimson-800: #871526;
  --crimson-700: #9B1B30;
  --crimson-600: #B23548;
  --crimson-100: #F4DDE2;

  --ink-950: #171413;
  --ink-800: #2E2A28;
  --ink-700: #4A4441;
  --ink-500: #76706C;
  --ink-300: #A9A39E;

  --cream-50: #F6F1E8;
  --cream-100: #EFE8DA;

  --stone-100: #EDEAE4;
  --stone-200: #DCD7CE;
  --stone-300: #C9C3B8;

  --gold-500: #B08A3E;
  --gold-300: #D9BE7E;
  --white: #FFFFFF;
}
```

### Surface rules

- Default slide: `--cream-50` background with `--ink-950` primary text.
- Cards: white background, `--stone-300` border.
- Hero band: `--crimson-700`.
- Closing/inverse slide: `--ink-950`.
- Crimson or dark backgrounds: white primary text, white at `55–85%` opacity for secondary text.
- Gold is an accent only: brand dots, dark-slide eyebrows, active progress, or highlighted figures.
- Do not introduce gradients. Keep color fields flat.

## 4. Typography

Import:

```css
@import url(
  "https://fonts.googleapis.com/css2?family=Spectral:wght@300;400;500;600;700;800&family=Inter+Tight:wght@300;400;500;600;700&family=Noto+Serif+TC:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap"
);
```

```css
--font-display: "Spectral", "Noto Serif TC", Georgia, serif;
--font-body: "Inter Tight", "Noto Sans TC", Arial, sans-serif;
--font-mono: "JetBrains Mono", Menlo, monospace;
```

### Type scale

| Role | Size | Weight | Line height | Notes |
|---|---:|---:|---:|---|
| Cover title | 96px | 700 | 1.02 | Max width about 920px |
| Main slide title | 76–88px | 700 | 1.02 | `-0.02em` tracking |
| Section heading | 56–64px | 600 | 1.05 | Short, balanced lines |
| Frame/card heading | 28–44px | 600 | 1.1–1.15 | Serif |
| Lead | 32px | 400 | 1.45 | Ink 700 |
| Body | 26px | 400 | 1.5 | Keep paragraphs short |
| Small body | 22px | 400 | 1.5 | Supporting detail |
| Eyebrow | 18–22px | 600 | normal | Uppercase, `0.18em` |
| Citation | 18–20px | 400 italic | 1.4–1.5 | Ink 500 |
| Chrome | 16–18px | 600 | normal | Uppercase, `0.12–0.14em` |
| Large statistic | 76–128px | 700 | 0.95 | Serif, tabular numerals |

### Hierarchy rules

- Headlines use Spectral and carry the intellectual tone.
- Body copy uses Inter Tight for compact readability at projection scale.
- Mono is reserved for week numbers, percentages, indexes, and compact metadata.
- Eyebrows are crimson on cream, gold on dark, and pale gold on crimson.
- Use `text-wrap: balance` on titles and `text-wrap: pretty` on paragraphs.
- Avoid all-caps headlines. Uppercase belongs only to small labels and chrome.

## 5. Persistent Chrome

Every standard slide has understated navigation at top and bottom.

### Top

- Brand/course identity on the left
- Section, topic, or progress on the right
- 16–18px body font, uppercase, wide tracking
- Add an `8px` circular gold brand dot before the identity

### Bottom

- Context on the left and slide number/topic on the right
- Place a flexible 1px rule between them
- Use `--stone-300` on cream and `rgba(255,255,255,0.2)` on dark fields

Chrome must remain visually secondary. Use muted ink or translucent white.

## 6. Core Components

### Eyebrow

Use above titles and card headings:

```css
font: 600 22px var(--font-body);
letter-spacing: 0.18em;
text-transform: uppercase;
color: var(--crimson-700);
```

Leave approximately `24–36px` between eyebrow and headline.

### Cards

```css
background: var(--white);
border: 1px solid var(--stone-300);
border-radius: 10px;
box-shadow: 0 1px 2px rgba(23,20,19,0.06),
            0 1px 1px rgba(23,20,19,0.04);
```

- Typical padding: `36px` for agenda cards, `48–56px` for feature panels.
- Keep shadows nearly imperceptible.
- Separate card metadata with a thin stone rule.
- Do not use floating, colorful dashboard cards.

### Statistics

- Numeral: Spectral 700, crimson on cream, gold on dark.
- Main figures: up to `128px`; card figures: about `76px`.
- Label: Inter Tight `19–22px`, ink 700.
- Source: italic `16–20px`, ink 500.
- Use tabular numerals and short labels.

### Keyword chips

- White or translucent surface
- `1px` stone border
- `2px` radius, not pill-shaped
- `22px` medium body text
- `12px 20px` padding
- Include a `6px` crimson dot; use gold on crimson

Chips are compact index terms, not buttons.

### Framework rows

Create three-column rows:

```css
grid-template-columns: 80px 1fr 1.2fr;
gap: 36px;
padding: 30px 0;
border-top: 1px solid var(--stone-300);
```

- Column 1: mono index in crimson
- Column 2: serif framework name plus small citation
- Column 3: concise practical interpretation
- Add a bottom border to the final row

### Institutional motif

Use the Luce Chapel silhouette as a low-opacity watermark:

- On crimson: white/crimson-compatible silhouette at `8–12%` opacity
- Never place it at full contrast
- Position it to the right or lower center, partially cropped if useful

## 7. Slide Families

### A. Cover

- Split canvas: cream left `58%`, crimson right `42%`
- Left side contains brand chrome, eyebrow, 96px title, lead, and three metadata fields
- Right side contains a subtle chapel watermark, institutional label, and oversized year
- Keep the crimson side sparse; it acts as a visual seal

### B. Course Overview

- Left: section statement, lead, and three large statistics
- Right: six agenda cards in a `3 × 2` grid
- Use consistent card heights and align metadata to card bottoms

### C. Week Opener

- Add a full-width crimson band approximately `280px` high at the top
- Begin main content around `220px` below the slide top so it overlaps the band visually
- Left: eyebrow, 76–80px title, short lead, keyword chips
- Right: white metric card with a `2 × 2` statistic grid
- The card may cross from the crimson region into the cream body

### D. Framework Slide

- Cream background with standard chrome
- Left narrow column: management focus, 56px thesis, short explanation, two numeric callouts
- Right wide column: three framework rows
- This layout should read like an annotated syllabus or journal contents page

### E. Closing Slide

- Full `--ink-950` background
- Two columns with generous whitespace
- Gold eyebrows and highlighted numbers
- Use thin translucent borders and nearly transparent white panels
- End with a strong question or synthesis, not a decorative slogan

## 8. Motion

Motion is quiet and informational:

- Chips: fade from `opacity: 0` and rise `10px`
- Duration: `360ms`
- Stagger: about `90ms`
- General content reveal: `480ms`, rising `8px`
- Number count-up: `900–1700ms`, ease-out cubic
- Preferred easing: `cubic-bezier(0.2, 0.6, 0.2, 1)`

Avoid zooms, spins, elastic easing, parallax, or continuous animation.

## 9. Content and Density

- One main argument per slide.
- Headlines should usually fit in 1–3 lines.
- Leads should be 2–4 lines and explain the managerial relevance.
- A metric panel should contain no more than four figures.
- A framework slide should contain exactly three primary rows when following the source pattern.
- Citations and sources remain visible but visually muted.
- Prefer short prose blocks over bullet lists.
- Use cards only for genuinely discrete items.

## 10. Do and Do Not

### Do

- Use warm cream instead of pure white for the canvas.
- Pair high-contrast serif headlines with compact sans-serif copy.
- Maintain strong left alignment and large outer margins.
- Use crimson for institutional authority and gold for small moments of emphasis.
- Keep borders thin, shadows subtle, and radii modest.
- Repeat the top/bottom chrome to create continuity.

### Do not

- Use gradients, neon colors, glassmorphism, or heavy drop shadows.
- Use oversized pill buttons or rounded dashboard widgets.
- Center every slide or rely on symmetric compositions.
- Add decorative icons where a number, rule, or typographic label is enough.
- Fill every empty area; whitespace is a core part of the style.
- Use gold as a large background color.

## 11. Minimal Slide Skeleton

```html
<section>
  <div class="slide cream">
    <div class="chrome-top">
      <div class="brand">
        <span class="brand-dot"></span>
        <span><strong>GMBA</strong> · Course Name</span>
      </div>
      <div>Section Label</div>
    </div>

    <main class="slide-content">
      <p class="eyebrow">Editorial label</p>
      <h2 class="h-section">A concise, argument-led headline.</h2>
      <p class="lead">A short explanation of why the argument matters.</p>
    </main>

    <div class="chrome-bottom">
      <span>Context</span>
      <div class="rule"></div>
      <span>01 / 15</span>
    </div>
  </div>
</section>
```

The result should resemble a carefully designed graduate-school publication adapted to a projection screen: rigorous, warm, and typographically confident.

## 12. Markdown-to-Deck Contract

Use this section as the input specification when generating a deck from Markdown. The generator may be a script, an AI tool, Quarto, Reveal.js, or a custom renderer, but it must interpret the same fields consistently.

### Document structure

1. Begin with one YAML front matter block for deck-wide metadata.
2. Separate slides with a horizontal rule containing exactly `---`.
3. Begin every slide with a level-two heading.
4. Put slide-specific YAML in a fenced `slide` block immediately below the heading.
5. Use only the documented section headings and list formats for structured content.

````markdown
---
title: "AI, Strategy & Social Innovation"
subtitle: "Course Introduction"
institution: "Tunghai University"
program: "Global MBA"
term: "Spring 2026"
author: "Brian Kim"
language: "en"
theme: "tunghai-editorial"
aspect_ratio: "16:9"
---

## AI, Strategy & Social Innovation

```slide
type: cover
eyebrow: "Course Introduction · Spring 2026"
```

A graduate seminar on AI as a strategic and organisational phenomenon.

---

## Six themes, mapped from firm to society

```slide
type: overview
eyebrow: "The shape of the course"
```

The seminar moves from individual adoption decisions to social impact.
````

### Deck-level fields

| Field | Required | Meaning |
|---|---|---|
| `title` | Yes | Deck title used in chrome and metadata |
| `subtitle` | No | Deck descriptor |
| `institution` | Yes | Institutional identity |
| `program` | No | School, department, or program |
| `term` | No | Academic term or date |
| `author` | No | Presenter or instructor |
| `language` | No | Content language; default `en` |
| `theme` | Yes | Use `tunghai-editorial` for this style |
| `aspect_ratio` | Yes | Must be `16:9` |
| `footer_left` | No | Global left footer override |
| `logo` | No | Optional local asset path |
| `motif` | No | Optional watermark asset path |

Use quoted strings when values contain punctuation, colons, percent signs, or non-Latin text.

## 13. Slide Metadata

Each slide must contain a fenced metadata block:

````markdown
## Slide title

```slide
type: week-opener
eyebrow: "Week 01 · Session 1 of 2"
section: "Week 01"
topic: "AI Strategy in Healthcare"
number: 3
```
````

### Common fields

| Field | Required | Meaning |
|---|---|---|
| `type` | Yes | Layout family |
| `eyebrow` | Recommended | Small uppercase label above the title |
| `section` | No | Left side of top or bottom chrome |
| `topic` | No | Right side of top chrome |
| `number` | No | Explicit slide number; otherwise generated |
| `background` | No | `cream`, `crimson`, or `dark` |
| `motif` | No | Local watermark or image path |
| `notes` | No | Speaker note text, not rendered on slide |

The Markdown level-two heading is always the visible slide title. Do not duplicate the title in metadata.

### Supported slide types

| Type | Intended use | Required structured sections |
|---|---|---|
| `cover` | Opening identity slide | Body lead; optional `Metadata` |
| `overview` | Agenda or course map | `Stats`, `Cards` |
| `week-opener` | Topic introduction | Body lead, `Keywords`, `Stats` |
| `framework` | Three theories or analytical lenses | Body lead, `Callouts`, `Frameworks` |
| `content` | General argument or explanation | Body; optional `Stats`, `Quote`, or `Figure` |
| `comparison` | Two-sided comparison | `Left`, `Right` |
| `figure` | Image-led evidence | `Figure`, optional `Stats` |
| `closing` | Synthesis, assessment, or next step | Body lead; optional `Items`, `Metadata` |

Choose the most specific type. Do not use `content` when another type clearly fits.

## 14. Structured Content Syntax

Structured blocks use level-three headings. Their names are reserved and case-sensitive.

### Lead paragraph

The first ordinary paragraph after the slide metadata becomes the lead. Keep it to approximately 35 words or fewer.

```markdown
AI adoption is a strategic decision, not a technical one. Watson Health shows how that decision can fail at scale.
```

Additional ordinary paragraphs become body copy.

### Stats

Use a bullet list with bold values:

```markdown
### Stats

- **$4B+** IBM acquisition spend
- **75%** Loss in acquisition value
- **$62M** Failed oncology pilot
- **200+** Hospital partnerships at peak

Source: IBM disclosures, 2015–2022.
```

Rules:

- Use two to four stats.
- The bold portion is the large displayed value.
- The remaining text is the stat label.
- A final paragraph beginning `Source:` becomes the muted source line.
- Preserve prefixes and suffixes such as `$`, `%`, `B`, `M`, `T`, and `+`.

### Keywords

```markdown
### Keywords

- AI adoption
- Strategic investment
- Build vs buy
- Vendor risk
- ROI framing
```

Render these as chips in source order. Use three to seven keywords.

### Cards

Each level-four heading creates one card:

```markdown
### Cards

#### Week 1

**AI Strategy in Healthcare**

Watson Health · Build vs buy

#### Week 2

**AI in the Medical Sector**

Regulation · Value chain
```

Mapping:

- Level-four heading: mono card label
- Bold paragraph: serif card title
- Final paragraph: muted card metadata

Use four to six cards. Overview slides use a three-column grid by default.

### Callouts

```markdown
### Callouts

- **$1B** 2022 sale price; from $4B+ invested
- **3** Frameworks this session
```

Render as compact inline number-and-label pairs below the introduction. Use no more than two.

### Frameworks

```markdown
### Frameworks

1. **Disruptive Innovation**
   Bower & Christensen (1995), *Harvard Business Review*.
   Explains why incumbents can misread the strategic promise of emerging AI.

2. **Technology Acceptance Model**
   Davis (1989), *MIS Quarterly*.
   Locates adoption failure in usefulness and workflow fit.

3. **Resource-Based View**
   Barney (1991), *Journal of Management*.
   Frames AI capability as a potential rare and inimitable resource.
```

Each item must contain:

1. Bold framework name
2. Citation on the next line
3. One practical interpretation on the following line

Use exactly three items for the standard framework layout. The renderer maps these to index, name/citation, and interpretation columns.

### Figure

```markdown
### Figure

![IBM Watson Health acquisition timeline](assets/IBM_Watson_Health.png)

Acquisition activity concentrated capability but did not solve clinical adoption.

Source: IBM public disclosures.
```

Mapping:

- Image alt text: accessibility description
- First paragraph after image: figure caption
- Paragraph beginning `Source:`: source line

Use local relative paths. Do not rely on remote images at render time.

### Quote

```markdown
### Quote

> AI adoption is an organisational redesign problem before it is a software procurement problem.

— Course synthesis
```

Render in Spectral with a thin gold left rule. Keep the quotation under 30 words.

### Comparison

```markdown
### Left

#### Build

- Greater control
- Accumulated internal capability
- Higher fixed cost

### Right

#### Buy

- Faster deployment
- Vendor dependence
- Lower initial capability requirements
```

Both columns should use parallel content structure and similar text length.

### Closing items

```markdown
### Items

- **Case analyses** Weekly written briefs | **40%**
- **Seminar participation** Framework application | **20%**
- **Capstone project** Silver-economy business model | **40%**
```

The pipe separates the left description from the right-aligned mono value.

### Metadata

```markdown
### Metadata

- Instructor: Brian Kim
- Program: Global MBA
- Format: 6 weeks · 18 hours
```

Cover slides render up to three fields in a bottom metadata row. Closing slides render them as compact information blocks.

## 15. Layout Mapping Rules

The renderer must apply these mappings without requiring inline HTML:

### `cover`

- Heading becomes the 96px cover title.
- First paragraph becomes the lead.
- `Metadata` becomes the three-field footer on the cream side.
- Deck `term` supplies the large year or term on the crimson side.
- Use deck `motif` or the Luce Chapel silhouette as the watermark.

### `overview`

- Heading and lead occupy the left column.
- `Stats` appears below the lead in one row.
- `Cards` occupies the right column.
- If more than six cards are supplied, create another slide instead of shrinking type.

### `week-opener`

- Apply the 280px crimson top band.
- Heading, lead, and `Keywords` occupy the left column.
- `Stats` becomes the white metric card on the right.
- Use two columns by two rows for four stats.

### `framework`

- Heading, lead, and `Callouts` occupy the left column.
- `Frameworks` occupies the right column.
- Do not reduce framework text below 18px. Split the slide if content overflows.

### `content`

- Use a 45/55 or 50/50 editorial grid based on available blocks.
- Prefer one dominant block plus one supporting block.
- Never place more than two cards or four stats on this type.

### `comparison`

- `Left` and `Right` become equal columns.
- Give both columns matching vertical alignment and visual treatment.
- Highlight only one decisive contrast in crimson.

### `figure`

- Use the image for approximately 45–55% of the canvas.
- Keep title, explanation, and source in the remaining column.
- Use `object-fit: cover` only when cropping does not remove meaningful evidence.

### `closing`

- Apply the dark background.
- Heading and lead occupy the left column.
- `Items` or next-step content occupies the right.
- Use gold for eyebrows and terminal values only.

## 16. Automatic Pagination and Overflow

The generator must preserve type size and split content rather than compressing it.

- Maximum title: approximately 90 characters or three lines.
- Maximum lead: approximately 35 words.
- Maximum body paragraph: approximately 70 words.
- Maximum body paragraphs per slide: two.
- Maximum stats: four.
- Maximum cards: six.
- Maximum framework items: three.
- Maximum keywords: seven.
- Maximum comparison bullets: four per column.

When a limit is exceeded:

1. Keep the original slide and add `(continued)` to a new slide's eyebrow, not its title.
2. Repeat the section/topic chrome.
3. Move complete content units; do not split a framework, card, or stat label.
4. Never shrink body text below `22px`, citations below `16px`, or titles below `54px`.

## 17. Image Selection and Treatment

- Prefer institutional architecture, documentary photography, diagrams, and evidence-bearing screenshots.
- Avoid generic AI imagery, glowing brains, robots, handshakes, and decorative stock photography.
- Use one dominant image rather than several small images.
- Apply no heavy filters. A subtle warm tone or low-opacity crimson overlay is acceptable.
- Every meaningful image requires descriptive alt text and a visible source when externally obtained.
- Decorative watermark assets should use empty alt text.

## 18. Accessibility and Language

- Maintain strong contrast: dark ink on cream, white on crimson or dark.
- Do not encode meaning by color alone.
- Keep source text readable at projection distance.
- Use semantic heading order: deck title, slide `##`, structured section `###`, card item `####`.
- Set the document language from `language`.
- For Chinese or Korean content, retain the same hierarchy and use the Noto fallback fonts.
- Avoid manual line breaks unless a title requires deliberate editorial phrasing.

## 19. Complete Markdown Example

````markdown
---
title: "AI, Strategy & Social Innovation"
subtitle: "Course Introduction"
institution: "Tunghai University"
program: "Global MBA"
term: "Spring 2026"
author: "Brian Kim"
language: "en"
theme: "tunghai-editorial"
aspect_ratio: "16:9"
motif: "assets/luce-chapel-silhouette.svg"
---

## AI, Strategy & Social Innovation

```slide
type: cover
eyebrow: "Course Introduction · Spring 2026"
```

A graduate seminar on artificial intelligence as a strategic and organisational phenomenon.

### Metadata

- Instructor: Brian Kim
- Program: Global MBA
- Format: 6 weeks · 18 hours

---

## Six themes, mapped from firm to society

```slide
type: overview
eyebrow: "The shape of the course"
section: "Course Overview"
```

The seminar moves from individual adoption decisions to industry disruption, infrastructure, public policy, and the longevity economy.

### Stats

- **6** Weekly sessions
- **18** Contact hours
- **18** Seminal readings

### Cards

#### Week 1

**AI Strategy in Healthcare**

Watson Health · Build vs buy

#### Week 2

**AI in the Medical Sector**

Regulation · Value chain

#### Week 3

**AI & Data as Strategic Assets**

Governance · Platforms

#### Week 4

**AI & IoT Operations**

Smart infrastructure

#### Week 5

**AI for Social Impact**

Public sector · ESG

#### Week 6

**Smart Silver Economy**

Capstone · Longevity

---

## AI Strategy in Healthcare

```slide
type: week-opener
eyebrow: "Week 01 · Session 1 of 2"
section: "Week 01"
topic: "AI Strategy in Healthcare"
```

AI adoption is a strategic decision, not a technical one. Watson Health shows how that decision can fail at scale.

### Keywords

- AI adoption
- Strategic investment
- Build vs buy
- Vendor risk
- ROI framing

### Stats

- **$4B+** IBM acquisition spend
- **75%** Loss in acquisition value
- **$62M** Failed oncology pilot
- **200+** Hospital partnerships at peak

Source: IBM disclosures, 2015–2022.

---

## A failed acquisition, read through three classic lenses

```slide
type: framework
eyebrow: "Management focus"
section: "Week 01"
topic: "Theoretical Foundations"
```

Students analyse the build-versus-buy decision by locating failure in strategic posture, organisational fit, and internal capability.

### Callouts

- **$1B** 2022 sale price; from $4B+ invested
- **3** Frameworks this session

### Frameworks

1. **Disruptive Innovation**
   Bower & Christensen (1995), *Harvard Business Review*.
   Explains why incumbents can misread emerging AI capabilities.

2. **Technology Acceptance Model**
   Davis (1989), *MIS Quarterly*.
   Locates adoption failure in usefulness and workflow fit.

3. **Resource-Based View**
   Barney (1991), *Journal of Management*.
   Frames AI capability as a potential source of sustained advantage.

---

## Six weeks. One question.

```slide
type: closing
eyebrow: "Course Close"
background: dark
```

When AI changes a market, what is the manager's job, and what frameworks equip you to do it well?

### Items

- **Case analyses** Weekly written briefs | **40%**
- **Seminar participation** Framework application | **20%**
- **Capstone project** Silver-economy business model | **40%**
````

## 20. Generator Acceptance Checklist

A generated deck matches this style only if:

- It renders at `1920 × 1080` or an equivalent 16:9 scale.
- Cream, crimson, ink, and gold match the documented tokens.
- Spectral is used for major headings and statistics.
- Inter Tight is used for body text and chrome.
- Standard slides have persistent top and bottom chrome.
- No text falls below the documented minimum sizes.
- Content overflow creates another slide instead of compressed typography.
- Cover, overview, week-opener, framework, and closing layouts follow their mappings.
- Sources, citations, and image attribution remain visible.
- Animation is limited to restrained fades, rises, and count-ups.
- The deck can be regenerated from Markdown without handwritten per-slide HTML.

## 21. Interactive HTML UI Profile

This section defines the reusable UI behavior for generated standalone HTML decks. It is content-agnostic and takes precedence over earlier motion guidance when the output is an interactive browser presentation.

### 21.1 Output and viewport behavior

- Generate one self-contained HTML file using the source Markdown filename plus the `_slide` suffix.
- Replace the Markdown extension with `_slide.html`.
- Example: `strategy.md` becomes `strategy_slide.html`.
- Preserve the source filename's original directory and base-name casing.
- If multiple Markdown files are used as content sources, use the primary content file for the output name.
- An explicitly requested output filename overrides this convention.
- Keep the internal stage fixed at `1920 × 1080`.
- Center the stage inside a fixed viewport with `overflow: hidden`.
- Scale the stage with `Math.max(viewportWidth / 1920, viewportHeight / 1080)` so it always fills the browser window.
- This is a `cover` strategy: non-16:9 screens may crop the top/bottom or left/right edges.
- Do not expose a dark letterbox area around the deck.
- Use `transform-origin: center`.
- Keep navigation controls low-opacity until hovered or focused.

```js
function fit() {
  deck.style.transform =
    `scale(${Math.max(innerWidth / 1920, innerHeight / 1080)})`;
}
```

### 21.2 Slide state

Keep every slide absolutely positioned on the stage. Do not switch slides with `display: none`, because outgoing and incoming slides must coexist during transitions.

```css
.slide {
  position: absolute;
  inset: 0;
  z-index: 0;
  display: block;
  visibility: hidden;
  opacity: 0;
  pointer-events: none;
  will-change: transform;
}

.slide.active {
  z-index: 2;
  visibility: visible;
  opacity: 1;
  pointer-events: auto;
}

.slide.transitioning-out {
  z-index: 3;
  visibility: visible;
  opacity: 1;
  pointer-events: none;
}
```

- Update `aria-hidden` whenever the current slide changes.
- Synchronize the URL hash with the current one-based slide number.
- Update the document title from the active slide's accessible label.
- Remove stale transition classes before starting another transition.
- Support rapid repeated navigation without leaving old slides visible.

### 21.3 Horizontal slide transitions

Transitions must be explicitly horizontal and direction-aware:

- Next slide: incoming slide travels from `translateX(100%)` to `0`; outgoing slide travels from `0` to `-100%`.
- Previous slide: incoming slide travels from `translateX(-100%)` to `0`; outgoing slide travels from `0` to `100%`.
- Duration: approximately `580ms`.
- Easing: `cubic-bezier(0.2, 0.6, 0.2, 1)`.
- Do not fade the entire slide during this transition.
- Keep both slides fully opaque so the movement reads as a clear lateral page change.

```css
.enter-from-right { animation: slideInRight 580ms cubic-bezier(.2,.6,.2,1) both; }
.enter-from-left  { animation: slideInLeft  580ms cubic-bezier(.2,.6,.2,1) both; }
.exit-to-left     { animation: slideOutLeft 580ms cubic-bezier(.2,.6,.2,1) both; }
.exit-to-right    { animation: slideOutRight 580ms cubic-bezier(.2,.6,.2,1) both; }

@keyframes slideInRight {
  from { transform: translateX(100%); }
  to   { transform: translateX(0); }
}
@keyframes slideInLeft {
  from { transform: translateX(-100%); }
  to   { transform: translateX(0); }
}
@keyframes slideOutLeft {
  from { transform: translateX(0); }
  to   { transform: translateX(-100%); }
}
@keyframes slideOutRight {
  from { transform: translateX(0); }
  to   { transform: translateX(100%); }
}
```

### 21.4 Card entrance motion

Cards must have an unmistakable horizontal slide plus fade-in. Apply this to metric cards, framework/axis cards, outcome cards, agenda cards, and equivalent discrete panels.

- Metric or right-column cards enter from `+100px`.
- Framework, axis, or left-column cards enter from `-100px`.
- Dominant outcome/feature cards enter from `+120px`.
- Standard duration: `860ms`; dominant feature card: about `920ms`.
- Keep cards fully transparent for the first `20%` of the animation.
- Reach approximately `0.78` opacity at `65%`, then finish at full opacity.
- Use the standard cubic easing.

```css
@keyframes cardSlideFromRight {
  0%   { opacity: 0; transform: translateX(100px); }
  20%  { opacity: 0; transform: translateX(76px); }
  65%  { opacity: .78; }
  100% { opacity: 1; transform: translateX(0); }
}

@keyframes cardSlideFromLeft {
  0%   { opacity: 0; transform: translateX(-100px); }
  20%  { opacity: 0; transform: translateX(-76px); }
  65%  { opacity: .78; }
  100% { opacity: 1; transform: translateX(0); }
}
```

Stagger cards in reading order:

| Card group | Recommended delays |
|---|---|
| Four metric cards | `160ms`, `270ms`, `380ms`, `490ms` |
| Three framework/axis cards | `340ms`, `470ms`, `600ms` |
| Dominant outcome card | `700ms` |

- Add a temporary state class such as `.card-ready` after the active slide has rendered.
- Remove `.card-ready` whenever a slide is left, then add it again on re-entry so card motion replays.
- Trigger the ready class after two `requestAnimationFrame` calls to ensure the browser commits the initial hidden state.

### 21.5 Number and chart animation

- Animate numeric values whenever their slide becomes active.
- Count-up duration: about `1200ms`.
- Use cubic ease-out: `1 - Math.pow(1 - progress, 3)`.
- Preserve prefixes, suffixes, commas, percentages, units, and quarter labels.
- Use tabular numerals.
- Cancel an element's previous animation frame before restarting it.
- Reset chart-ready classes on slide exit and replay chart transitions on re-entry.
- For bar or progress charts, animate from width `0` to a CSS custom property target such as `--fill`.
- Chart duration: approximately `1200ms`, using the standard cubic easing.

### 21.6 Navigation

Interactive decks must support:

- Right Arrow, Down Arrow, Page Down, and Space: next slide
- Left Arrow, Up Arrow, and Page Up: previous slide
- Home: first slide
- End: final slide
- Previous and next buttons
- A current/total counter using two-digit numbering
- URL hash navigation

Prevent the browser's default scrolling behavior for handled presentation keys.

### 21.7 Reduced motion

Respect `prefers-reduced-motion: reduce`.

- Disable slide transition animations.
- Disable card movement and fade animations.
- Render all cards at full opacity with no transform.
- Show number targets immediately.
- Render chart bars at their final values with no transition.
- Preserve all content and navigation functionality.

### 21.8 Print behavior

For print:

- Remove viewport fixation and stage scaling.
- Render every slide as a `1920 × 1080` page.
- Force all slides to display.
- Remove card opacity and transforms.
- Disable all animations and transitions.
- Hide interactive navigation controls.
- Add `page-break-after: always` to each slide.

### 21.9 UI acceptance checklist

An interactive HTML deck is complete only if:

- The browser window has no letterbox background.
- Forward and backward navigation visibly move in opposite horizontal directions.
- Slide transitions do not fade the whole slide.
- Cards visibly slide and fade in with a readable stagger.
- Card, number, and chart animations replay when revisiting a slide.
- Rapid navigation does not leave transition classes or duplicate visible slides.
- Reduced-motion users receive static, fully visible content.
- Printing shows every card and every slide without hidden or transformed elements.
- HTML and extracted JavaScript pass syntax validation.
