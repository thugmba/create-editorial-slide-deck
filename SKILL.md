---
name: create-editorial-slide-deck
description: Create or regenerate polished, self-contained interactive HTML presentation decks from Markdown content. Use when a user asks to turn a Markdown document, report, strategy, syllabus, outline, or notes into presentation slides; requests an editorial academic slide style; or needs reusable 1920x1080 browser slides with navigation, charts, count-up numbers, card animations, print support, and accessible reduced-motion behavior.
---

# Create Editorial Slide Deck

Create a standalone HTML presentation from the user's primary Markdown content file. Preserve factual meaning while editing prose for projection readability.

## Workflow

1. Read the primary Markdown source and identify its argument, sections, quantitative data, deadlines, citations, and author metadata.
2. Read [references/style-guide.md](references/style-guide.md). Apply its visual system, layouts, interaction behavior, accessibility rules, and acceptance checklist.
3. Inspect nearby HTML, CSS, images, and project conventions. Reuse relevant local patterns without copying stale content.
4. Plan one argument per slide. Split overflowing material instead of reducing type below the guide's minimum sizes.
5. Select charts only when the source supports them:
   - timelines or Gantt charts for dated milestones;
   - bars for comparisons or progress;
   - count-up figures for prominent numeric targets;
   - structured cards for discrete goals, frameworks, or categories.
6. Generate a self-contained HTML file beside the primary Markdown file.
7. Name the output `{source_basename}_slide.html`, unless the user explicitly provides another name.
8. Implement keyboard, button, hash, print, and reduced-motion behavior.
9. Validate HTML structure and extracted JavaScript syntax. Confirm slide numbering, citations, animation replay, and content completeness.

## Content Rules

- Use the source language unless the user requests another language.
- Do not invent figures, dates, sources, organizations, authors, or claims.
- Keep visible citations for sourced claims and externally obtained visuals.
- Prefer short slide prose over copying long Markdown paragraphs.
- Use exact dates and units from the source.
- If the user specifies a slide count or order, treat it as a hard requirement.

## Editing Rules

- Modify the requested output deck, not unrelated HTML files.
- Preserve user-authored files and unrelated workspace changes.
- Keep the result dependency-free where practical; remote font imports are acceptable.
- Use semantic sections and accessible labels.
- Do not add decorative institutional logos or motifs unless the user supplies or explicitly requests them.

## Verification

At minimum:

```bash
sed -n '/<script>/,/<\/script>/p' output_slide.html | sed '1d;$d' > /tmp/slide-deck.js
node --check /tmp/slide-deck.js
```

Also parse the HTML, count slides, verify displayed page totals, and check that required content appears in the generated file. If a browser runtime is available, inspect the rendered deck at multiple viewport ratios.
