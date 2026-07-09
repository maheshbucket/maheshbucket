# The Self-Learner’s Atlas

A homeschool curriculum mind map for one long project: raising a child from ~age 2 until they are a **capable independent self-learner** (~12–16) — able to pick a hard new domain, build their own learning plan, execute it, and ship proof.

It synthesizes three bodies of knowledge:

1. **The world’s strongest national curricula** — Finland, Singapore, Japan, Estonia, England, IB, Cambridge, India’s NEP 2020 — each mined for its load-bearing mechanism, not its flag.
2. **The great homeschool pedagogies** — Montessori, Charlotte Mason, classical trivium, Waldorf, Reggio Emilia, unschooling, project-based, mastery learning.
3. **The science of learning and the AI era** — reading science, retrieval/spacing research, self-determination theory, executive function — plus the new literacies (AI, epistemics, code, money, attention) for children who will never know a world without capable AI.

## Files

| File | What it is |
|---|---|
| [`mindmap.html`](./mindmap.html) | **The interactive atlas.** Open in any browser — fully self-contained, no network needed. Pan, zoom, search, highlight age stages, and tap any node for milestones, well-loved resources, and lineage. |
| [`curriculum.md`](./curriculum.md) | The same tree as readable text — print it, edit it, argue with it. |
| [`research-report.md`](./research-report.md) | The cited deep-research report the map was checked against. |

## How the map is organized

- **Right side — the WHAT.** Seven domains: Language & Literacy, Mathematics, Science & Nature, History/Geography/Culture, Arts/Music/Making, Body/Heart/Character, and the AI-Era Toolkit.
- **Left side — the WHEN and HOW.** The Journey (five age stages, each with a *gate*: signs of readiness, not birthdays) and How Learning Works (traditions, nations, learning science, family rhythms, the parent’s changing job, AI tutors used well).
- **Every node** carries a description; most carry **milestones** (“you’ll know it’s working when…”), **named resources** homeschoolers consistently rate highly, and **lineage** (which system or research tradition the idea is borrowed from).

## Editing the map

The tree lives in one place: the `<script id="curriculum-data">` block at the top of `mindmap.html`. Node fields:

```
n: name            d: description        a: [minAge, maxAge]
m: [milestones]    r: [[resource, note]] b: lineage/provenance
c: [children]      side: +1 right / -1 left (top level only)
col: --c1..--c8 color token (top level only)
```

`curriculum.md` is generated from the same data, so edit the data block (or regenerate) rather than editing both by hand.

## Principles baked in

- **Ages are windows, not deadlines** — advance on readiness gates, not birthdays.
- **Reading is non-negotiable #1**; mastery-paced math is #2; everything else compounds on those.
- **Protect play early** (Finland starts school at 7 and leads Europe), protect motivation always.
- **AI explains, the child produces, the parent audits** — instrument, never oracle.
- **The parent’s teaching role sunsets by design**: architect → coach → project manager → agent.
