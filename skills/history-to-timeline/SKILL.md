---
name: history-to-timeline
description: Turn historical events, dynasties, wars, reforms, movements, cultural history, city history, or history PDFs/EPUB/DOCX/TXT/HTML/Markdown into an interactive visual timeline webpage with low-text event cards, cause-effect chains, actors, maps, memory hooks, and AI illustration prompts or generated images. Use when the user asks to explain history visually, make a historical timeline, help remember historical events, create a history learning page, turn a history book/report into timeline, or make history easier to memorize with images.
---

# History To Timeline

Create a visual-first history timeline for learners who struggle to remember events. The output should reduce text, emphasize visual memory, and show cause-effect relationships clearly.

## Modes

- **File mode**: use when the user provides a history PDF/EPUB/DOCX/TXT/HTML/Markdown.
- **Public-source mode**: use when the user names a historical event, period, dynasty, city, movement, war, reform, or cultural topic.
- **Mixed mode**: use the file as the primary source and public sources for date/fact verification.

## Workflow

1. Collect source material.
   - File mode: prefer `~/.codex/skills/book-to-webpage/scripts/extract.py <file> --mode text` when available. Save extracted text into `<topic-slug>.history.kb/`.
   - Public-source mode: browse for current public sources. Prefer official museums, libraries, universities, archives, public-domain historical texts, encyclopedias, and scholarly resources.
   - For disputed events, use multiple sources and mark uncertainty.

2. Build a compact knowledge base for non-trivial topics:
   - `INDEX.md`: topic, time range, geographic scope, source list, period map.
   - `events.md`: date, event, actors, place, cause, result, source, confidence.
   - `actors.md`: states, factions, people, institutions, social groups.
   - `causes.md`: long-term causes, triggers, turning points, consequences.
   - `visual-plan.md`: image cards, map needs, chart types, memory hooks.
   - `full_text.md` and `metadata.json` when a file was extracted.

3. Convert history into a visual learning contract:

```json
{
  "meta": {
    "topic": "安史之乱",
    "timeRange": "755-763",
    "region": "唐朝",
    "sourceMode": "public|file|mixed",
    "thesis": "一句话说明这段历史为什么重要"
  },
  "eras": [
    {"id": "before", "label": "爆发前", "color": "#315f7d"}
  ],
  "events": [
    {
      "date": "755",
      "title": "安禄山起兵",
      "era": "outbreak",
      "place": "范阳",
      "actors": ["安禄山", "唐玄宗"],
      "cause": "边镇权力膨胀与中央失衡",
      "result": "叛军南下，唐朝进入长期战乱",
      "memoryHook": "边镇像一把被养大的刀，最后反向刺向中央",
      "visual": {
        "type": "illustration|map|diagram|chart",
        "prompt": "A historically grounded educational illustration..."
      },
      "source": "source note",
      "confidence": "high|medium|low"
    }
  ],
  "actors": [],
  "causeEffect": [],
  "memoryCards": []
}
```

4. Render a single-file HTML page unless the user asks otherwise.
   - Use a visual hero with topic, time range, map/scene motif, and one-line thesis.
   - Include filters by stage, actor, geography, or theme.
   - Use event cards with strict text limits.
   - Include source chips and confidence labels.
   - Keep all CSS and JS inline.

## Visual-First Requirements

- Target 60-75% of the page area for visuals: illustrations, maps, diagrams, timelines, actor cards, flow charts, or memory cards.
- Avoid long paragraphs. Each event card should contain:
  - one date
  - one title
  - one 20-35 word summary
  - one memory hook
  - one source chip
- Prefer 8-15 key events over exhaustive chronology unless the user asks for detail.
- Add a memorable visual metaphor for each major event, but do not distort the historical claim.
- Use image prompts when actual AI images are not generated. If image generation is available and appropriate, generate simple educational illustrations.
- Use maps or route diagrams when geography matters.
- Use actor/faction cards when many groups are involved.
- Use cause-effect flow when the user needs to understand why events happened.

## Image Guidance

For each key stage, produce either an image or an image prompt.

Good history-learning image prompts:

- historically grounded, educational illustration
- clean composition, low clutter
- one focal action or symbol
- labeled objects only when useful
- no gore, no sensational violence
- avoid photorealistic claims for ancient events
- include period-appropriate clothing, architecture, terrain, and artifacts when known

Prompt template:

```text
Educational historical illustration for [topic/event], [period/region].
Scene: [one memorable moment].
Key visual metaphor: [simple metaphor].
Include: [actors/objects/place].
Style: clean editorial history textbook illustration, muted colors, accurate but not photorealistic, readable composition, no gore.
```

## Chart And Layout Selection

- **Chronology**: vertical timeline or horizontal scroll timeline.
- **Cause-effect**: flow diagram or domino chain.
- **Actors**: faction cards, relationship graph, role matrix.
- **Geography**: map, route line, region comparison.
- **Rise/fall**: area chart, power balance chart, before/after panel.
- **Memory review**: flashcard grid with image, date, keyword, one-line hook.

## Historical Rigor

- Do not invent precise dates. Use "约", "前后", "传统说法", or confidence labels when needed.
- Separate cause, trigger, event, and consequence.
- Avoid single-cause explanations for complex history.
- Distinguish primary source, later historical interpretation, and modern summary.
- Cite public URLs or local file/page references in the final answer.

## Relationship To Biography To Timeline

Use `biography-to-timeline` for one person's life. Use this skill when the subject is a broader historical process involving multiple actors, places, institutions, or causes.

Save output as `<topic-slug>-history-timeline.html`.
