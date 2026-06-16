# linkedin-post

A Claude Code skill that drafts and evaluates LinkedIn posts with a **Planner → Generator →
Evaluator** harness, then hands you a paste-ready body plus a manual-posting guide. It does **not**
auto-publish via the API — you post it yourself. (For automated publishing, use
`linkedin-post-harness`.)

The methodology ports Anthropic's
[Harness Design for Long-Running Application Development](https://www.anthropic.com/engineering/harness-design-long-running-apps)
(Prithvi Rajasekaran, 2026) — role separation, context resets, rubric evaluation, context-anxiety
and self-evaluation-bias prevention — to LinkedIn writing.

## What it does

- **3-role harness** — Planner writes the spec + sprint contract; Generator drafts; Evaluator
  scores each round against a rubric. Generator never grades its own work.
- **Short / medium / long** posts (LinkedIn cap 3,000 chars) with 3 hook candidates per spec.
- **Anti-slop grading** — strategic coherence, originality/insight, craft, action clarity; cliché
  and AI-tell openings are penalized.
- **Infographic visualization** — when the post conveys structure, attach a plugin-independent
  static image or document (PDF) carousel; diversify visual types.
- **Manual posting output** — a copy-paste body (markdown stripped, blank lines preserved with
  U+2800, links moved to the first comment) plus a posting checklist.

## Structure

```
linkedin-post/
├── SKILL.md                       # Skill definition (harness, roles, rubric, posting rules)
├── references/
│   ├── harness-principles.md      # Source-article principle mapping
│   ├── post-patterns.md           # Length/hook/structure templates + AI-slop checklist
│   └── posting-guide.md           # Manual posting guide + troubleshooting
└── examples/
    └── claude-sessions-run/       # A real R1–R3 run (claude-sessions promo post)
```

## Usage

This skill is invoked by Claude Code, not run directly. Trigger it by asking Claude to write a
LinkedIn post (EN: "write a LinkedIn post about …"; KO: "링크드인 글 써줘").

1. Provide the topic, audience, and goal (awareness / conversion / hiring / announcement / thought
   leadership), plus any constraints (language, tone, length, required phrases, link/image).
2. The Planner writes `spec.md` and pauses for your "go".
3. Each round: Generator drafts → Evaluator scores → revise until the rubric passes.
4. On pass you get `final_post.md`, a paste-ready body, and a manual-posting guide. You publish it.

## Output

Working directory `linkedin-post/` is created inside your project, containing `spec.md`,
`post_v1.md`…`post_vN.md`, `critique_v1.md`…, `handoff.md`, and `final_post.md`.

## Related

- **linkedin-post-harness** — same harness, with actual publishing via the LinkedIn UGC Posts API.
