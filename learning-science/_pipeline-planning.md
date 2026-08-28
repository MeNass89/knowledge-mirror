---
tags: [learning-science, planning, pipeline]
created: 2026-04-14
updated: 2026-04-14
---

# Pipeline — Planification

Le flux pour transformer un cours brut en roadmap d'etude structuree.

## Flux

```
Cours brut (PDF, syllabus)
    │
    ▼
┌─────────────────────────┐
│ 1. PARSE                 │  Identifier les chapitres,
│                          │  sections, concepts
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ 2. LAYERS STRATIFICATION │  [[layers-of-learning]]
│ L1: forces structurantes │  Orbit test
│ L2: mecanismes           │  Spawning rule
│ L3: details              │  Tri pour flashcards
│ L4: trivia               │  RemNote only
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ 3. ROADMAP / BATCHING    │  Grouper les KW en batches
│ L1 batches d'abord       │  Progression intra-layer
│ Puis L2 batches          │  avant inter-layer
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ 4. PROGRESSION           │  Cycle par batch :
│ Per batch :              │  Encode → Revise → Next
│ [[_pipeline-encoding]]   │
│ [[_pipeline-revision]]   │
│ Repeat until all batches │
└──────────┘
```

## Mapping Claude Code ICS
- Parse → P0 (Syllabus Priming)
- Layers Stratification → P1 (Roadmap Builder — KW extraction + stratification)
- Roadmap/Batching → P1 output (ordered batches)
- Progression → P2-P4 cycle (Slow Feeding → Inquiry → Syllabus Update → next batch)

## Cross-References
- Execute : [[_pipeline-encoding]], [[_pipeline-revision]]
- Support : [[_pipeline-cognitive-optimization]]
- Technique cle : [[layers-of-learning]]
