---
name: biography-to-timeline
description: Turn a person's biography PDF/EPUB/DOCX/TXT/HTML/Markdown or public-source biographical materials into an interactive timeline webpage. Use when the user asks to make a biography timeline, life timeline, historical figure page, author/artist/founder profile, public-source timeline for figures such as Su Shi, Li Bai, Steve Jobs, Einstein, or when they provide a biography file and want an explorable chronology.
---

# Biography To Timeline

Create a source-backed interactive timeline for a person. Support two modes:

- **File mode**: the user provides a biography file such as PDF, EPUB, DOCX, TXT, HTML, or Markdown.
- **Public-source mode**: the user names a person and asks for a timeline using public information.

## Workflow

1. Identify the input mode.
   - If a local file exists, use file mode.
   - If only a person name is provided, use public-source mode.
   - If both are provided, prefer the file as the primary source and use public sources only to fill dates or verify facts.

2. Extract and collect source material.
   - File mode: prefer `~/.codex/skills/book-to-webpage/scripts/extract.py <file> --mode text` when available. Save `full_text.txt` and `metadata.json` into `<person-slug>.bio.kb/`.
   - Public-source mode: browse current public sources. Prefer official archives, university pages, museums, encyclopedias, public-domain historical texts, reputable cultural institutions, or primary documents.
   - For ancient or historical figures, use multiple sources and explicitly mark uncertain dates.

3. Build a biography knowledge base when the task is more than a quick answer:
   - `INDEX.md`: person name, lifespan, source list, chronology map, uncertainty notes.
   - `events.md`: dated events with source, confidence, era, place, people involved.
   - `themes.md`: recurring themes such as exile, patronage, invention, poetry, politics, family, faith, health, business, artistic style.
   - `works.md`: major works/products/books/poems/inventions with date and context.
   - `relationships.md`: important people, institutions, rivals, mentors, collaborators.
   - `full_text.md` and `metadata.json` when a file was extracted.

4. Create the timeline contract before rendering:

```json
{
  "meta": {
    "person": "Name",
    "lifespan": "1037-1101",
    "subtitle": "One-line interpretation",
    "sourceMode": "file|public|mixed"
  },
  "eras": [
    {"id": "early", "label": "Early Life", "color": "#2f6f9f"}
  ],
  "events": [
    {
      "date": "1057",
      "title": "Event title",
      "era": "early",
      "place": "Optional place",
      "summary": "What happened and why it matters.",
      "tags": ["poetry", "politics"],
      "source": "Source name, page, section, URL, or note",
      "confidence": "high|medium|low"
    }
  ],
  "themes": [
    {"name": "Exile", "description": "How this theme shapes the life."}
  ]
}
```

5. Render a single-file HTML timeline unless the user asks for another format.
   - Include filters by era/theme.
   - Include a source panel.
   - Include confidence labels for disputed dates.
   - Include places and works when relevant.
   - Keep all CSS and JS inline so the file opens offline.

## Historical Figures

For figures like Su Shi, Li Bai, Du Fu, Tao Yuanming, Wang Anshi, or Ouyang Xiu:

- Prefer Chinese authoritative public sources when available, such as museum/university pages, public-domain classical texts, encyclopedic entries, and official cultural resources.
- Distinguish exact dates from traditional or approximate dates.
- Include official career events, exile/demotion, travel, important works, literary style shifts, friendships, political conflicts, and late-life legacy.
- Do not invent precise dates when sources only give a year or reign period.
- When translating names or titles, keep the Chinese original and optionally add pinyin or English.

## Visual Guidance

- The first screen should show the person, lifespan, central thesis, and a visual signal related to their domain.
- Use a vertical timeline for life chronology; use side panels for themes, relationships, works, and source notes.
- Choose visual motifs from the person, not generic biography decoration:
  - Poet: paper, ink, places, poems, official posts.
  - Founder/inventor: products, companies, launches, technical turns.
  - Artist: periods, media, patrons, exhibitions.
  - Political figure: offices, conflicts, reforms, exile, alliances.
- Avoid a marketing landing page. The timeline itself is the primary experience.

## Source Rules

- Do not quote long passages from copyrighted biographies.
- Public-source mode must browse for current URLs and cite sources in the final answer.
- If a biography PDF is copyrighted, summarize and transform; do not reproduce long text.
- Use source chips or source notes for major claims.
- For uncertain historical facts, write "约", "传", "多数学者认为", or mark confidence as medium/low.

## Reuse

You may reuse:

- `book-to-webpage` extractor for PDF/EPUB/DOCX/TXT/HTML/Markdown text extraction.
- Existing single-file HTML patterns from previous biography timeline outputs.
- `report-to-dashboard` source-backed discipline for citations and confidence notes.

Save output beside the source file or in a named demo directory as `<person-slug>-timeline.html`.
