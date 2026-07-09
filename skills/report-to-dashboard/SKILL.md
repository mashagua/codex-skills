---
name: report-to-dashboard
description: Turn long PDF/HTML/Markdown/Word business reports, industry reports, research reports, annual reports, market reports, white papers, or policy reports into an interactive dashboard-style webpage with KPIs, charts, infographics, trends, segment comparisons, risks, source-backed insights, and executive actions. Use when the user asks to make a dashboard from a report, convert a report to a webpage, analyze a PDF report visually, create an interactive report summary, make the result more chart-heavy, reduce text, or produce an infographic-style dashboard.
---

# Report To Dashboard

Create a single-file interactive dashboard from a long report. The output is not a generic summary: it should feel like an analyst dashboard with metrics, charts, trends, evidence, filters, segment comparisons, risks, and recommended actions.

Default to **visual-first** when the report contains enough numbers. Put charts before prose, make explanatory text short, and let users read patterns from the visuals.

## Workflow

1. If the source is a PDF/EPUB/DOCX/TXT/HTML/Markdown file, extract text first.
   - Prefer the installed `book-to-webpage` extractor when available:
     `python3 ~/.codex/skills/book-to-webpage/scripts/extract.py <report-file> --mode text`
   - If extraction fails, run:
     `python3 ~/.codex/skills/book-to-webpage/scripts/extract.py --check`
   - Copy `full_text.txt` and `metadata.json` into `<report-name>.kb/`.

2. Build a report knowledge base.
   - For reports larger than 50K tokens, do not load the whole report at once.
   - Use `rg`, `grep`, `sed`, `pdftotext`, or structured parsers to locate sections, tables, and figure captions.
   - Create these files when producing a reusable dashboard:
     - `INDEX.md`: report title, publisher, date, key sections, source map.
     - `metrics.md`: numeric claims, units, populations, year, page or section source.
     - `segments.md`: region, industry, company, demographic, product, or scenario slices.
     - `risks.md`: risk statements, uncertainty, assumptions, limitations.
     - `actions.md`: recommended decisions, owners, time horizon, evidence.
     - `full_text.md` and `metadata.json`.

3. Design the dashboard around the report's decision surface.
   - Executive reports: KPI strip, trend cards, risk heatmap, action table.
   - Market reports: market size, growth drivers, segment matrix, competitor map.
   - Annual reports: revenue/profit/cash flow, business segments, risk factors, outlook.
   - Policy reports: affected groups, eligibility/impact matrix, timeline, decision tree.
   - Workforce reports: job growth/decline, skills, industries, regions, training actions.
   - Infographic dashboard: hero question, side navigation, one large primary chart, 2-4 supporting charts, oversized KPI cards.

4. Generate a single HTML file unless the user asks for an app.
   - Use source-backed claims. Every metric card or insight should include a source note such as page, section, figure, or table.
   - Use interactive controls where they clarify the report: tabs, filters, sortable tables, metric toggles, detail drawers, hover tooltips.
   - Use charts only when the underlying data is explicitly present or has been carefully extracted.
   - Do not invent missing numbers. If a value is qualitative, label it as qualitative.
   - Keep prose short: prefer labels, captions, legends, tooltips, and one-sentence takeaways over paragraphs.

## Dashboard Contract

Before rendering, organize content into this shape:

```json
{
  "meta": {
    "title": "Report title",
    "publisher": "Publisher",
    "date": "Publication date",
    "sourceFile": "path or URL"
  },
  "kpis": [
    {"label": "Metric", "value": "42%", "delta": "+5pp", "context": "What it means", "source": "p. 12"}
  ],
  "charts": [
    {
      "type": "sankey|bar|ranked_bar|donut|stacked_bar|line|heatmap|treemap|map|flow|waterfall",
      "title": "Chart title",
      "takeaway": "One sentence",
      "data": [],
      "source": "Figure, table, page, or section"
    }
  ],
  "sections": [
    {
      "id": "skills",
      "label": "Skills",
      "insight": "Main finding",
      "visual": "bar|matrix|timeline|heatmap|table|cards",
      "items": []
    }
  ],
  "risks": [
    {"risk": "Risk", "severity": "high|medium|low", "evidence": "Source-backed explanation"}
  ],
  "actions": [
    {"action": "Decision or next step", "owner": "Role", "horizon": "Now|Next quarter|Long term", "evidence": "Why"}
  ]
}
```

## Visual Standards

- Keep the first screen useful: title, source, KPI strip, and one main chart or insight panel.
- Favor dense but readable analysis over landing-page styling.
- Use restrained colors with semantic accents: green for growth, red for risk, amber for uncertainty, blue for neutral information.
- Include a source panel or inline source chips so the user can audit where claims came from.
- Make the page work offline: inline CSS and JS; avoid external dependencies unless already present in the project.
- For visual-first dashboards, target at least 60-70% of the page area as charts, KPI cards, ranking lists, maps, flows, or matrices.
- Use a large editorial question as the headline when it helps the report feel like an infographic, for example "未来5年，哪些工作会消失？"
- Avoid long body paragraphs inside cards. Use a short title, one number or visual, one caption, and a source chip.
- Use iconography for KPI cards when it clarifies the metric, but do not depend on external icon CDNs.

## Chart Selection

Choose charts by data shape:

- **Labour-market churn / movement between states**: Sankey or flow chart.
- **Created vs displaced vs net change**: waterfall, stacked bar, or grouped KPI cards.
- **Top growing / declining jobs**: ranked horizontal bar list.
- **Skill disruption or composition**: donut, progress ring, or 100-person pictogram.
- **Industry or region comparison**: heatmap, small multiples, or matrix.
- **Trend over time**: line chart or slope chart.
- **Risk and barriers**: severity heatmap or quadrant.
- **Policy or employer actions**: priority matrix or ranked action board.

For WEF Future of Jobs-style reports, a strong default layout is:

1. Hero question and source line.
2. Sidebar navigation by topic.
3. Primary Sankey/flow: current jobs -> created/displaced/transformed -> future jobs.
4. Two ranked lists: top growing jobs and top declining jobs.
5. Donut or ring chart: skills disrupted / skills stable.
6. KPI cards: jobs created, jobs displaced, skills disrupted, employers prioritizing upskilling.
7. Optional heatmap: industries or regions.

## Reuse From Book To Webpage

If `~/.codex/skills/book-to-webpage/templates/` exists, you may reuse its base HTML, components, or themes. Adapt book-style components into report components:

- `causal_chain` -> drivers and consequences.
- `timeline` -> market/policy/change timeline.
- `matrix` -> segment comparison.
- `decision_tree` -> scenario or recommendation logic.
- `questions` -> executive follow-up questions.

The final artifact should be saved beside the source report, usually as `<report-name>-dashboard.html`.
