---
name: biography-to-timeline
description: Turn a person's biography PDF/EPUB/DOCX/TXT/HTML/Markdown or public-source biographical materials into an interactive timeline webpage with draggable chronology, linked places/maps, emotional arc, documentary-style turning-point cards, works/products, and source-backed life interpretation. Use when the user asks to make a biography timeline, life timeline, historical figure page, author/artist/founder profile, public-source timeline for figures such as Su Shi, Li Bai, Steve Jobs, Einstein, or when they provide a biography file and want an explorable chronology.
---

# Biography To Timeline

Create a source-backed interactive life story interface for a person. It should feel less like a static chronology and more like an explorable documentary: drag through time, jump by place, inspect turning points, and see the person's emotional arc.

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
   - `places.md`: important locations, coordinates when known, events/works connected to each place.
   - `emotion-arc.md`: inferred emotional states by period, evidence, confidence, and source notes.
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
      "place": {"name": "Optional place", "lat": 30.67, "lng": 104.06},
      "summary": "What happened and why it matters.",
      "cause": "What led to this event.",
      "consequence": "What changed afterward.",
      "emotion": {"score": 72, "label": "spring-like success", "evidence": "short source-backed note"},
      "works": [{"title": "Work title", "excerptNote": "short non-copyright note"}],
      "cardType": "turning_point|work|place|relationship|crisis|recovery",
      "tags": ["poetry", "politics"],
      "source": "Source name, page, section, URL, or note",
      "confidence": "high|medium|low"
    }
  ],
  "places": [
    {"name": "Huangzhou", "lat": 30.45, "lng": 114.87, "eventIds": ["e1079"], "works": ["前赤壁赋"]}
  ],
  "emotionArc": [
    {"date": "1079", "score": 18, "label": "crisis", "eventId": "e1079", "evidence": "source note"}
  ],
  "themes": [
    {"name": "Exile", "description": "How this theme shapes the life."}
  ]
}
```

5. Render a single-file HTML timeline unless the user asks for another format.
   - Include filters by era/theme.
   - Include a draggable or horizontally scrollable time axis. Selecting a year/event should update the active card, map/place panel, works panel, and emotion marker.
   - Include place linkage. Clicking a map marker or place list item should jump to events that happened there and show works/products created there.
   - Include an emotion curve when source material supports it. Treat it as an interpretation, not a measured fact.
   - Include documentary-style key event cards with cause, consequence, people involved, works, and a short "why it matters" note.
   - Include a source panel.
   - Include confidence labels for disputed dates.
   - Include places and works when relevant.
   - Keep all CSS and JS inline so the file opens offline.

## Required Interactions

Prioritize these interactions for rich biography pages:

1. **Draggable timeline**
   - Use a range slider, horizontal scroll rail, or draggable timeline scrubber.
   - The active event should update nearby panels without page reload.
   - Show era bands so the user can see "spring-like rise -> crisis -> exile -> recovery" at a glance.

2. **Place linkage**
   - Provide a map-like panel even if using a simplified hand-drawn/SVG map instead of a real map library.
   - Each marker should link to events and works from that location.
   - For historical figures, exact coordinates are helpful but optional; city/province-level markers are acceptable when precise coordinates are uncertain.

3. **Emotion curve**
   - Build an `emotionArc` from source-backed life context: success, grief, exile, illness, creative peak, reconciliation, late-life decline.
   - Label it clearly as "inferred from historical record / works / letters", not objective measurement.
   - Use confidence labels when the inference is weak.

4. **Documentary cards**
   - Each major turning point should read like a short documentary scene:
     - situation before
     - trigger
     - decision/action
     - immediate result
     - long-term meaning
   - Keep the visible card concise; put deeper detail in expandable sections or hover/tooltips.

## Historical Figures

For figures like Su Shi, Li Bai, Du Fu, Tao Yuanming, Wang Anshi, or Ouyang Xiu:

- Prefer Chinese authoritative public sources when available, such as museum/university pages, public-domain classical texts, encyclopedic entries, and official cultural resources.
- Distinguish exact dates from traditional or approximate dates.
- Include official career events, exile/demotion, travel, important works, literary style shifts, friendships, political conflicts, and late-life legacy.
- For poets and writers, connect places to works: where they wrote, what happened there, and how the place shaped the text.
- For emotion curves, infer from events and works carefully. Example: "乌台诗案/贬黄州" can be low point; "赤壁赋时期" can be creative recovery, but mark this as interpretive.
- Do not invent precise dates when sources only give a year or reign period.
- When translating names or titles, keep the Chinese original and optionally add pinyin or English.

## Visual Guidance

- The first screen should show the person, lifespan, central thesis, and a visual signal related to their domain.
- Prefer a timeline workbench layout: draggable timeline across the top or middle, map/place panel on one side, active documentary card on the other, and emotion curve below.
- A vertical timeline is acceptable for simple pages, but rich pages should include timeline scrubbing and place linkage.
- Use side panels for themes, relationships, works, places, emotion interpretation, and source notes.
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
