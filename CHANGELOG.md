# Changelog

## [1.1.0] — 2026-06-17

Infographic visualization directive added for LinkedIn attachments, plus first versioned release
(`VERSION` + `CHANGELOG.md`) and a GitHub `README.md`.

### Added
- **Infographic Visualization (Attachments)** section — when the post conveys structure (process,
  comparison, framework, metrics, topic breakdown), a visual carries it. Single image or document
  (PDF) carousel. Maximize and diversify types (mind map, flowchart, architecture, chart/graph,
  timeline, sequence, webtoon, and other creative visualizations beyond the listed types).
- **Plugin-independent standalone images only** — self-contained PNG/JPG/SVG (or PDF for a
  document carousel), uploaded directly to LinkedIn. No diagram/chart/Mermaid embed, widget,
  iframe, or external link-preview. `mmdc` → PNG for Mermaid; image-gen → PNG for webtoon/custom;
  multi-slide → assemble into a PDF. The Evaluator flags structural posts shipped text-only and
  checks attached visuals are plugin-independent with diversified carousel types.
- Manual Posting image specs updated with the plugin-independence rule.
- `VERSION` (1.1.0), `CHANGELOG.md`, and `README.md` introduced; repository initialized.
