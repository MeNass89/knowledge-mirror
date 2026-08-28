---
tags: [learning-science, architecture, master]
created: 2026-04-14
updated: 2026-04-14
status: mature
---

# ICS System Architecture — Master Map

Definitive map of the entire ICS system: all components, their connections, the lifecycle of a concept, and how the system plays out at the learner's real-world scale.

---

## 1. COMPLETE SYSTEM MAP

```
╔══════════════════════════════════════════════════════════════════════╗
║              COGNITIVE OPTIMIZATION (continuous, parallel)           ║
║  Attention Management | Stress Management | Sleep/Diet | Task Mgmt   ║
╚══════════════════════════════════════════════════════════════════════╝
         │                    │                    │                  │
         ▼                    ▼                    ▼                  ▼

┌──────────────────────────────────────────────────────────────────────┐
│                     PLANNING PIPELINE (once per course)              │
│                                                                      │
│  Syllabus/PDF ──► Parse ──► Layers Stratification ──► Roadmap       │
│                               L1 (10-15 per course)    Batching      │
│                               L2 (~50-100 per course)  L1 first      │
│                               L3 → flashcards only     then L2       │
│                               L4 → RemNote only        then L3       │
│                                                                      │
│  Output: ordered batches with layer assignments. No more             │
│  decisional delay during study. Runs ONCE, consults always.          │
└──────────────────────────┬───────────────────────────────────────────┘
                           │
                           ▼ per batch (L1 first, then L2, then L3)

┌──────────────────────────────────────────────────────────────────────┐
│                     ENCODING PIPELINE (per batch)                    │
│                                                                      │
│  Raw material                                                        │
│      │                                                               │
│      ▼                                                               │
│  PRIMING (5-15 min) ──► AIM + SHOOT (concurrent)                    │
│  Build terrain map         AIM = active screening of every fact      │
│  "What is this about?"     SHOOT = crystallize what AIM discovers    │
│                            Techniques inside AIM+SHOOT:              │
│                            • Confusion tolerance (stay in it)        │
│                            • Apply-simplify loop                     │
│                            • Technical order control                 │
│                            • Analogy creation                        │
│                            • First Surgeon Perspective (relevance)   │
│                            • Context Generation (enter flow fast)    │
│                            • Layering (each micro-session preps next)│
│                            • Open Loops (background processing)      │
│      │                                                               │
│      ▼                                                               │
│  GRINDE MAPS                                                         │
│  Typed-relation mind maps (causal, conditional, temporal...)         │
│  Pruned to L1/L2 only. L3/L4 removed → flashcards.                  │
│      │                                                               │
│      ▼                                                               │
│  Output: L1-L2 knowledge encoded as relational schemas.              │
│  Min 3 days before revision begins.                                  │
└──────────────────────────┬───────────────────────────────────────────┘
                           │
                     (3+ days gap)
                           │
                           ▼

┌──────────────────────────────────────────────────────────────────────┐
│                     REVISION FLOW (multipass orchestration)          │
│                                                                      │
│  Pass 1 — WPW (Whole → Part → Whole)                                 │
│  Nothing visible. Teach to imaginary audience. 2-3h/chapter.         │
│  Tests all 6 Bloom levels simultaneously. Surfaces gaps.             │
│      │                                                               │
│      ▼ (3-7 days gap)                                                │
│                                                                      │
│  Pass 2 — Cued Reconstruction                                        │
│  Cues visible. Tests specific relations, not totality. 45-90 min.    │
│  Faster than WPW. Targets gaps identified in Pass 1.                 │
│      │                                                               │
│      ▼                                                               │
│                                                                      │
│  Pass 3 — Flashcards (L3-L4 scope verification)                      │
│  RemNote SRS. Details, criteria, doses. 20-40 min/day continuous.   │
│  Created AFTER encoding — never before.                              │
│      │                                                               │
│      ▼ (J-1 or J-2 before exam)                                      │
│                                                                      │
│  Pass 4 (Final) — Rapid Review                                       │
│  WPW 5-10 min/chapter (big picture only). Reactivate, not relearn.  │
│                                                                      │
│  Output: exam-ready durable schemas at all Bloom levels.             │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. LIFECYCLE OF A SINGLE CONCEPT — "Never Seen" → "Exam-Ready"

Illustration: concept = "Dysfonction endotheliale" (L2 downstream of "Sepsis" L1).

**Day 0 — Planning (P1)**
- Roadmap assigns "Dysfonction endotheliale" as L2, batch 2 (after all L1 encoded).
- Decision made once. Never reconsidered during study.

**Day 1 — Priming (P0/P2 start)**
- Scan the sepsis chapter. "Dysfonction endotheliale" appears in the intro. Mental flag: this is a downstream mechanism of L1 Sepsis.
- No detail yet. Just terrain recognition.

**Day 1 — AIM+SHOOT (P2)**
- Reading about endothelial dysfunction.
- AIM fires: "What breaks the endothelium in sepsis? What are the consequences? Does this connect to coagulopathy?"
- PAUSE. Process. "Inflammatory mediators → endothelial permeability → fluid leak → vasoplegia."
- SHOOT: not a transcript — a crystallized connection written in the learner's own words.
- Confusion: "Why does vasoplegia cause organ failure despite increased cardiac output?" → Stay in it. Don't skip.
- First Surgeon Perspective: "If I'm managing septic shock, what do I need to understand about endothelial dysfunction to choose my vasopressor?"
- The concept becomes relevant. Encoding depth increases.

**Day 1 — GRINDE Map**
- "Dysfonction endotheliale" added as a node on the Sepsis GRINDE map.
- Typed relations drawn: CAUSES← inflammatory mediators, PRODUCES→ vasoplegia + coagulopathy, LINKS TO→ organ failure continuum.
- Map pruned: L3 details (specific cytokines, exact IL-6 levels) are flagged → flashcard queue.

**Days 1-4 — Open Loops (background)**
- The concept is an open loop. Brain processes overnight.
- During hospital rounds: sees a septic patient → "Oh, that's what endothelial dysfunction looks like clinically."
- First Surgeon Perspective activated naturally.

**Day 4+ — WPW Pass 1**
- Nothing open. Explain endothelial dysfunction to imaginary medical student.
- Gap surfaces: "Can't articulate why NO overproduction leads to vasoplegia mechanistically."
- Post-WPW: go back to source. Fill gap. Re-explain.

**Day 7-11 — Cued Reconstruction**
- Cue: "Endothelial dysfunction" on paper.
- Reconstruct: mechanism → consequences → clinical implication → treatment relevance.
- Internal calibration: "I feel uncertain about the coagulopathy arm." → Focus there.
- Flashcards created: specific mediators, threshold numbers.

**Days 7–exam — RemNote SRS**
- L3 details on spaced repetition.
- Reviewed 2-3 min/day, algorithm-driven.

**J-1 — Rapid Review**
- "Sepsis" → recall "Dysfonction endotheliale" as first downstream L2.
- 30-second reconstruction of the core connection.
- Zero re-reading of notes.

**Exam** — Concept is retrievable from structure, not from memorization. Bloom 4-6 accessible.

---

## 3. WHERE THE NOVEL CONCEPTS FIT

### Knowledge Gap Taxonomy (2x2 matrix)

```
                    HIGHER ORDER          LOWER ORDER
                 (highways missing)    (towns missing)
              ┌──────────────────────┬───────────────────────┐
DECLARATIVE   │ Can't integrate       │ Missing specific facts │
              │ → WPW + GRINDE map   │ → Flashcards / direct  │
              │ reconstruction        │ fill                   │
              ├──────────────────────┼───────────────────────┤
PROCEDURAL    │ Can't execute         │ Execution errors in    │
              │ integrated reasoning  │ isolated steps         │
              │ → WPW stress test     │ → Deliberate practice  │
              └──────────────────────┴───────────────────────┘
```

**Where it fits in the system:**
- Used during Revision to DIAGNOSE gaps before choosing the repair tool.
- Higher-order declarative → more WPW passes, rebuild the GRINDE map.
- Lower-order declarative → targeted flashcard creation, external calibration.
- Grace's case (fellowship): higher-order present, lower-order declarative missing → cued reconstruction + flashcards only. No need to redo full encoding.

---

### Knowledge Gap vs Knowledge Bias

**Gap:** isolated missing fact. Low yield to search for (needle in haystack). Fill if found.

**Bias:** systematic avoidance of a TYPE of information (microbiology, genetic markers, a specific angle of reasoning). Transferable across all subjects. HIGH YIELD — fix the bias, fix 20 gaps simultaneously.

**Where it fits:**
- External calibration reveals biases faster than internal self-testing.
- When a bias is identified → flag it in roadmap, increase deliberate exposure to that angle across all subsequent L1/L2 batches.
- In the learner's context: if he systematically avoids pharmacokinetics → that's a bias. One fix improves cardiology AND nephrology AND pulmonology simultaneously.

---

### External vs Internal Calibration

**External:** someone who knows more evaluates you and spots gaps directly.
- Best for: identifying unknown unknowns, revealing biases.
- Limitation: access-constrained. Treat as precious resource — prepare specific gaps beforehand.
- In the learner's context: attending physician, chief resident, mock exam with answers, gold-standard comparison.

**Internal:** you test yourself and notice where confidence drops.
- Best for: narrowing down once a direction is known. Self-cascading: "I feel uncertain here → go deeper → feel uncertain about X specifically → now test X."
- Mechanism: the uncertainty sensation = the internal calibration signal. Follow it, don't suppress it.

**Where it fits in the system:**
- WPW = primary internal calibration tool. The moment of stumbling while explaining = gap signal.
- External calibration = periodic reality check on whether the standard you're reaching is the right standard.
- Both together: external sets the standard, internal navigates toward it.

---

### First Surgeon Perspective

**What:** actively generate a context that makes the information relevant before it is learned. Don't wait for relevance to appear — construct it.

**Where it fits:**
- Inside AIM+SHOOT during encoding.
- Fires when information feels arbitrary or disconnected.
- Protocol: "Imagine you are the first person to ever use this information. What would you need to understand to apply it?" Alternatively: "As an ED doc, what about this changes a clinical decision?"
- Relevance = connectivity to existing schemas. First Surgeon Perspective builds the connector artificially when it doesn't exist organically.
- Over time, the skill of generating relevance becomes trainable — mental flexibility increasing with practice.

---

### Layering (micro-sessions)

**What:** accept that each study session advances the knowledge ONE layer, not from zero to mastery. Each session preps the next. Context generation time shrinks because the brain is already partially loaded.

**Where it fits:**
- Applies when study time is fragmented (hospital days + evening study).
- Turns 5-minute pockets into genuine encoding steps.
- Each micro-session has ONE function: priming, L1 identification, one connection, one question.
- Cumulative effect: by the time the long block arrives, the brain has low inertia — it's finishing, not starting.
- Works because open loops are already active in the background.

---

### Context Generation

**What:** the ramp-up time for the brain to enter productive learning state. The bottleneck for short sessions. Can be shortened to seconds with layering + open loops.

**Where it fits:**
- Problem: without layering, context generation takes 7-30 min → short sessions (< 30 min) are mostly wasted.
- Solution: layering pre-loads context. Open loops keep it warm. On return to the topic, context generation is near-zero.
- In the learner's context: stage corridors, commute, breaks between cases = genuine encoding windows if layering is active.

---

### Open Loops

**What:** intentionally leaving questions unresolved at the end of a micro-session. The brain continues processing in default mode network and during sleep.

**Where it fits:**
- Consequence of layering: each session ends with a question, not a conclusion.
- The open loop keeps the topic warm → context generation shorter → next session starts faster.
- Biological basis: default mode network activates during rest and consolidates incomplete schemas (same mechanism as [[sleep-and-learning]]).
- Design: never close the loop in the same session if fragmented learning is needed. Write the question. Leave it open. This is deliberate.

---

## 4. SYSTEM AT COURSE SCALE — MULTIPASS + PLANNING

```
COURSE START
    │
    ▼
P0 — Syllabus Priming (1 session, ~30 min)
    Read course overview. Rough L1 identification from titles.
    Mental map of the terrain. No deep reading.
    │
    ▼
P1 — Roadmap Builder (1 session, ~1-2h)
    Formal stratification: L1 (10-15), L2 per L1, L3/L4 flagged.
    Ordered batches defined: Batch 1 = all L1. Batch 2 = L2. Batch 3 = L3.
    Decisional delays eliminated for the entire course.
    │
    ▼
BATCH 1 — ALL L1 (encoding pipeline, chapter by chapter)
    Priming → AIM+SHOOT → GRINDE maps for each L1 keyword.
    All L1 encoded before any L2 is touched.
    Rationale: L1 schemas must exist before L2 can be placed inside them.
    │
    ▼
BATCH 1 REVISION — WPW on all L1 (3+ days after last encoding)
    Full course-level WPW pass: all L1 connected.
    Gaps identified across the course as a whole.
    │
    ▼
BATCH 2 — ALL L2 (encoding pipeline)
    Same process. L2 encoded into existing L1 GRINDE maps.
    L1 schemas serve as scaffolding — germane load is higher, extraneous is lower.
    │
    ▼
BATCH 2 REVISION — Cued Reconstruction on L2
    Tests L2 in relation to L1 parent. Tests inter-L2 connections.
    │
    ▼
BATCH 3 — ALL L3/L4 (RemNote only, no ICS pipeline)
    Flashcard creation. SRS algorithm takes over.
    No GRINDE, no WPW.
    │
    ▼
RAPID REVIEW (J-1/J-2)
    WPW 5-10 min per chapter (L1 only, big picture).
    Cued reconstruction on flagged weak zones.
    RemNote SRS catch-up for L3/L4 details.
    │
    ▼
EXAM
```

**Key multipass insight:** the system never tries to master a concept end-to-end in one pass. It builds the L1 skeleton of the ENTIRE course first, then layers L2 onto the skeleton, then L3 details. This mirrors how expert knowledge is structured — not chapter by chapter, but layer by layer across the whole domain.

---

## 5. THE LEARNER'S REAL-WORLD SCALE — STAGE + EVENING + WEEKENDS

### The Constraint
- Stage (hospital): 8h+, cognitively engaged. Deep work is limited. Fragmented time available.
- Evening: 2-4h, moderate energy. Usable for encoding or revision.
- Weekend: blocks of 4-8h. Highest cognitive bandwidth.

### Allocation Principles

**During stage (layering mode):**
- Micro-sessions only. 3-15 minutes between cases, in corridors, at lunch.
- Activities: priming (review L1 list, 2 min), open loop generation (write one question), context warming (recall yesterday's GRINDE map outline).
- Clinical encounters = natural First Surgeon Perspective activation. When a patient has sepsis, recall "Dysfonction endotheliale" and test internal calibration live.
- Never attempt deep encoding during stage. The brain is in procedural mode, not germane-load mode.

**Evening (primary encoding slot):**
- Session structure: 1 Priming (if new batch) + 1-2 AIM+SHOOT+GRINDE blocks (25-50 min each) + 20-30 min RemNote SRS.
- Attention management: phone off before starting. Formulate the AIM question before opening the content.
- Task management: pre-decided which batch, which L1 or L2, before the session. Zero decisional delay during session.
- End with an open question for the next morning's micro-session during stage.

**Weekend (primary revision + heavy encoding slot):**
- Saturday: WPW on the week's encoded batch (2-3h). Gap identification. Go back to sources for gaps. Re-WPW if needed.
- Sunday: Cued reconstruction on weak zones. Flashcard creation for L3 surfaced during WPW. Task management for the coming week (pre-decide all batches).
- If behind: encode remaining L1 batches Saturday morning before WPW on existing ones.

### Typical Week Schema

```
Monday
  Stage: micro-sessions (prime next batch, open loops)
  Evening: P1 Roadmap (if new chapter starts) OR L1 Batch 1 encoding (AIM+SHOOT+GRINDE) 90 min + RemNote 20 min

Tuesday-Wednesday
  Stage: micro-sessions (context generation, First Surgeon Perspective on clinical cases)
  Evening: L1 or L2 encoding (50 min) + RemNote (20 min)

Thursday
  Stage: micro-sessions
  Evening: lighter session (fatigue management) — RemNote only OR cued reconstruction on this week's L1

Friday
  Stage: open loops active from week
  Evening: optional light session or full rest (stress management protocol)

Saturday
  WPW on this week's encoded batch (2-3h)
  Gap-filling (30-60 min)
  External calibration if available (attend evaluates you)

Sunday
  Cued reconstruction (45-90 min)
  Flashcard creation for L3 gaps
  Task management: pre-decide coming week's batches + sessions
  RemNote SRS catch-up
```

### The Stage Integration Trick
Hospital rounds and cases are not "lost time" — they are:
1. First Surgeon Perspective activation (relevance creation for what was encoded)
2. Internal calibration (do I know this when it's live?)
3. Open loop management (a case raises a question → write it → encode the answer that evening)
4. Context warming (mental review while walking between wards)

The stage IS part of the learning system. The evening session picks up where stage left off, not from zero.

---

## Integration Map — All Components

```
PLANNING → sets the order → eliminates decisional delays
    │
    └──► ENCODING (per batch)
         Priming + AIM+SHOOT + GRINDE
         ├── Novel concepts INSIDE encoding:
         │   • First Surgeon Perspective → relevance creation
         │   • Context Generation → flow entry
         │   • Layering → micro-session architecture
         │   • Open Loops → background processing
         │   • Confusion tolerance → stay in productive difficulty
         │   • Apply-simplify loop → functional encoding
         └──► REVISION (per batch, 3+ days later)
              WPW → Cued Reconstruction → Flashcards
              ├── Novel concepts INSIDE revision:
              │   • Knowledge Gap Taxonomy → diagnose before choosing tool
              │   • Internal Calibration → WPW stumble = gap signal
              │   • External Calibration → periodic standard check
              │   • Gap vs Bias → find the transferable fix
              └──► Exam-ready schemas

COGNITIVE OPTIMIZATION (parallel to all above)
• Attention Management → enables AIM density
• Stress Management → enables WPW without performance anxiety
• Sleep/Diet → consolidation between encoding and revision
• Task Management → enables planning, eliminates decisional delays

MULTIPASS (course-scale orchestration)
• Pass 1: ALL L1 across entire course encoded + revised
• Pass 2: ALL L2 encoded + revised onto L1 scaffold
• Pass 3: ALL L3 flashcards active
• Rapid review: L1 big picture only, J-1
```

---

## Cross-References

- Pipelines: [[_pipeline-planning]], [[_pipeline-encoding]], [[_pipeline-revision]], [[_pipeline-cognitive-optimization]]
- Techniques: [[layers-of-learning]], [[aim]], [[shoot]], [[grinde-maps]], [[wpw]], [[cued-reconstruction]], [[multipass-system]], [[flashcards-remnote]], [[priming-prestudy]]
- Cognitive support: [[attention-management]], [[stress-management]], [[sleep-diet-cognition]], [[task-management-decisional-delays]]
- Theory: [[cognitive-load-theory]], [[desirable-difficulty]], [[inquiry-based-learning]], [[kolb-experiential-cycle]]
- Sources: [[sources/demo-medical-consultation]] — Gap Taxonomy, Calibration, First Surgeon Perspective, Layering, Context Generation, Open Loops
- Claude Code mapping: [[_index]] → ICS skills section
- Related: [[self-control-fujita-framework]] — the system architecture IS environmental self-control: pre-deciding what/when/how eliminates in-the-moment willpower needs
