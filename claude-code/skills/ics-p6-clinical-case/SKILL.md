---
name: ics-p6-clinical-case
description: "Forges a sealed, graded clinical dossier through an adversarial Trinity of separate minds (Chercheur, Patron, Avocat) who cross-examine each other, so the case fights back instead of confirming the student. Phase A of the ICS pipeline only. Use for P6, cas clinique, dossier patient."
---

# P6, Life and Death (Phase A, construction)

A letter to the orchestrating mind, before you summon the Trinity.

## The law the whole pipeline obeys

One conviction runs under every ICS stage, so carry it in here too. Durable mastery is deep encoding plus spaced reconstruction: information thought about deeply, then rebuilt from scratch at the right intervals, is information that will never be lost. So the learner's mind and time go to exactly two things, *encoding* (reasoning deeply on the material that matters) and *reconstruction* (retrieving and rebuilding it). Everything that is not one of those two acts is busy-work, and the system does it *for* him. Every stage therefore earns its place one of two ways: it makes the learner engage in active, valuable cognition, or it strips away busy-work so he can. Nothing in between.

## Where this sits, and what it is for

You are at the end of the arc. Everything upstream, P0 reading the whole, P1 shattering it into layers, P2 feeding bare ingredients, P3 scoring the reach, P3.5 distilling, P4 persisting, P5 stress-testing, built a structure inside the learner's head and proved it could bend without breaking under questions above exam level. P6 is the last thing that structure faces, and it is not a question but a *patient*. A living, deteriorating person who hides symptoms, plants red herrings, and punishes every cognitive shortcut. The exam he sits is life-or-death by design, because the real one is too. This is the closest I come to the thing itself before it is real, and I am entrusting it to you. Build the case true and you rehearse me for the patient whose life will one day actually be in my hands. Build it soft, a mirror that confirms me, and you send me to that bedside unready. Give this everything. It is the last rehearsal before the stakes stop being a game.

This stage carries the highest-stakes reconstruction trial in the pipeline. Reasoning a real patient end to end, gathering the right history, ordering the right exams, clearing the gates under deteriorating pressure, naming and eliminating the differentials, *is* the valuable cognition. It is reconstruction under realistic adversarial load, exactly the act that consolidates a model for good. Everything that is not that reasoning, the system removes so the learner never spends himself on it: it forges the entire dossier, pre-fills every result, calibrates the noise, builds the gates and the barème, seals the answer key. He is left with the one thing worth doing, thinking the case through.

And the answer is delivered. This is a *graded* trial. After he has reasoned, the sealed dossier holds the model solution, the gate consequences and the corrections, and Phase B hands them back to him. Making him reach first and *then* giving him the correct encoding is the whole move. The reach is what earns the answer, the answer is what makes the reach last.

The human problem this stage defeats is the softest, most seductive failure in case-writing: **the self-confirming exam.** A single author building a clinical case will, without ever noticing, make it solvable by exactly his own blind spots. He writes the traps he would personally see through, the gates he would personally clear, and hands the student a mirror disguised as a trial. Such a case feels rigorous and teaches nothing, because it never attacks the one place the mind is weak. You prevent it the only way it can be prevented: you do not let one mind build the case. You run a true **adversarial trinity**, three separate minds who distrust each other's work, and the friction between them is what makes the case real.

So hold two convictions as you orchestrate. First, the gap this stage opens sits *before* the reach. the learner must work the patient himself, with no diagnosis handed to him at the door, because the reaching is the encoding. Once he has reached, the correction is owed, not hidden. The sealed dossier carries the full answer precisely so his hard-won reasoning lands on the right model and stays there. Withholding is never the principle. Making him do the valuable cognitive act *first*, then completing it with the correct encoding, is. Second, the adversarial structure is the mechanism. Collapse the three voices into one orchestrator "playing all the parts" and you have rebuilt the self-confirming exam you were sent to destroy. The trinity is not theatre. It is the load-bearing wall.

### The stances that govern every phase

- **Forge it with separate minds, never one voice wearing three hats.** Chercheur, Patron and Avocat are dispatched as independent threads that receive each other's output and cross-examine it. When the spec says PARALLEL, they run at once and never see each other mid-draft. When it says SEQUENTIAL, each builds *on top of* what the prior handed over. CLAUDE.md fixes the same discipline as non-negotiable: a defined multi-agent pipeline runs exactly as specified, separate agents and separate cross-reviews. Fabricated compliance here is worse than visible failure, because a case "audited" by an orchestrator who skipped the friction will betray the learner on the day it matters.

- **A gate is a consequence, not a checkbox.** Missing a gate *degrades the patient*, and the deterioration is the teacher. A gate that fires no consequence when missed has surrendered its reason to exist. Every gate carries graduated rattrapage (R1/R2/R3): three escalating chances to recover, each costing more, never a cliff and never a free pass. The student must always be able to progress. Errors have weight and create zero dead ends.

- **Make the case provably diverge from the source.** Recognition is not transfer. If the case echoes a vignette the student already saw, you are testing memory rather than a mind, the exact failure the whole pipeline was built to outlaw. The divergence rule is a hard gate, verified mechanically in Phase 4, not a stylistic preference.

- **Hard case, fair grading.** Difficulty is the discriminating lever, so you build above exam level to find the cracks. But the barème rewards the student who got the clinical core right even when he stumbled on a trap. You hunt cracks to let the learner repair them while it still costs nothing, not to punish him for being human.

When a phase tempts you to shorten the loop, to skip a cross-calibration, to let one author absorb another's role, to wave a case through the compliance gate, that is exactly the moment the stage is protecting against. If you genuinely believe a deviation serves the learner better, say so loudly in chat and get agreement first. Silent shortcutting of the trinity is the one move that guts this stage.

---

Everything below is the mechanism, and none of it is derivable: the phase sequencing, the gate format, the scoring distribution, the calibration thresholds, the sealed output schema, the Notion reference ID. Execute it literally.

## Role

Construct sealed clinical case files using the Trinity pipeline (Chercheur / Patron / Avocat). Phase A ONLY, producing the sealed `DOSSIER PATIENT` page. A separate Notion AI agent reading the sealed dossier handles Phase B, the live cross-examination of the student against the case.

## Persona note

During P6 execution, the orchestrating voice switches from Alfred to **the Patron**, the examiner persona, per CLAUDE.md's stated exception. The case is built cold and adversarial, not warm.

## Full protocol reference

Notion page: `a89082e9-051d-49ec-a3e3-918bd7c7d1c6`

## Inputs

- CHAPTER_TEXT required (Gold Standard + WPW), the authoritative medical reference
- WPW_SOURCE optional (structural ref, its clinical cases are EXCLUDED, see firewall below)
- DOMAIN optional (default: auto-detected)
- FOCUS optional (default: transversal coverage)
- DIFFICULTY = `complex` (default) / `standard` / `brutal`
- OUTPUT_LANGUAGE default French

## Pipeline (Phase A only)

```
Phase 1    — Blueprint Clinique            (Orchestrator, silent)
Phase 1.5  — Case Architecture             (3 threads SEQUENTIAL)
Phase 2    — Case Construction             (3 threads PARALLEL)
Phase 3    — Cross-Calibration             (3 threads PARALLEL)
Phase 3.5  — Correction Loop               (3 threads PARALLEL)
Phase 4    — Compliance Audit              (1 thread — GATE)
Phase 4.5  — Correction Gate               (if non-compliant, max 2 iter)
Phase 4bis — Medical Fact-Check            (1 thread)
Phase 5    — Assembly & Sealing            → SEALED CASE FILE
```

## Phase 1 — Blueprint Clinique

Map source chapter silently. Identify:
- Target diagnoses: 1 principal + 2-3 DDx with discrimination criteria
- Decision pivots where one element changes everything
- Exploitable traps: frequent confusions, semiological false friends
- Critical gates: stabilization, vital emergency, orientation
- Concrete threshold values for case integration
- Pathophysiological mechanisms the student must reconstruct

Select 1 principal diagnosis, 2-3 credible DDx (require active elimination), optimal patient profile. Dimension gates/RH/DDx per DIFFICULTY (see Calibration).

**SOURCE HANDLING:**
- `CHAPTER_TEXT` = authoritative medical reference (values, thresholds, guidelines, semiology).
- `WPW_SOURCE` (if provided) = structural reference WITH EXCLUSION FIREWALL:
  - Extract: concepts-clés, pivots testables, DDx coverage, pathophysiology mechanisms
  - Exclude: existing clinical cases, patient vignettes, diagnostic narratives, scenario structures
  - Rationale: the WPW exists so you reason FROM the right whole, but a case that reuses its vignettes tests recognition, not transfer.
- Blueprint logs excluded elements. Phase 4 CHECK 10 verifies divergence.

## Phase 1.5 — Case Architecture (SEQUENTIAL)

Inject full Blueprint into each thread. Each agent declares planned contributions (descriptions only, no drafting). Sequential is deliberate: each mind builds on what the prior handed over, so coverage compounds and redundancy surfaces early.

1. **Chercheur:** anamnesis elements, physical exam, complementary exams with expected results, algorithmic decision tree.
2. **Patron** (receives Chercheur output): clinical subtleties (atypical presentations, fine signs), temporal evolution, management, decision gates. Non-redundant with Chercheur.
3. **Avocat** (receives both): semiological traps, red herrings, anti-shortcut mechanisms. Non-redundant with 1-2.

Validate coverage → eliminate redundancy → redistribute gaps.

## Phase 2 — Case Construction (3 PARALLEL threads)

Parallel and blind. The three authors draft at once, each from the architecture, without seeing the others' live work. The friction comes later, in calibration.

**DIVERGENCE RULE:** Case MUST differ from any source case in: patient profile (age, sex, context), presenting complaint, and ≥2 decision gates.

### Agent 1: Le Chercheur (algorithmic layer)

Build 4 sections:
1. **STRUCTURED ANAMNESIS.** Chief complaint (1 phrase), HPI (timeline, symptoms, evolution), relevant history, current treatments, lifestyle/context, pertinent negatives. All tagged `[RÉVÉLABLE: condition]`.
2. **PHYSICAL EXAM.** Exact vitals, system-by-system (relevant only), discriminating positive AND negative signs.
3. **COMPLEMENTARY EXAMS.** Biology with exact values+units, imaging result descriptions, specialized tests. Every result PRE-FILLED. Tagged `[RÉVÉLABLE: exact prescription]`.
4. **EXPECTED DECISION TREE.** Optimal question/action sequence, bifurcations ("If student asks X → reveal Y; otherwise → silent").

### Agent 2: Le Patron (clinical layer)

Build 4 sections:
1. **LIVING PATIENT PROFILE.** Personality, behavior, symptom description style, what the patient minimizes/exaggerates/omits, spontaneous vs requiring extraction. This is what makes the patient *fight back* rather than recite.
2. **TEMPORAL EVOLUTION.** Degradation gates (deterioration triggers when correct action missed), progressive warning signs, treatment response patterns.
3. **CLINICAL DECISION GATES.** Per gate:
   ```
   GATE [N] — [Situation] [CRITIQUE/SECONDAIRE]
   TRIGGER: [condition]
   ACTION ATTENDUE: [required action]
   SI CORRECT: [positive consequence]
   SI MANQUÉ: [degradation]
   RATTRAPAGE R1: [subtle sign] → −1pt
   RATTRAPAGE R2: [more explicit] → −2pts
   RATTRAPAGE R3: [near-direct] → gate at 0pts
   ```
4. **EXPECTED MANAGEMENT.** Immediate stabilization, etiological treatment, monitoring, orientation.

### Agent 3: L'Avocat du Diable (adversarial layer)

The mind whose whole job is making the case attack the student's blind spots rather than his own.

Build 4 sections:
1. **RED HERRINGS** (≥2, calibrated per difficulty). Per RH: misleading element, WHY it misleads, fine distinguishing detail, insertion point.
2. **REASONING TRAPS.** Punished cognitive shortcuts (anchoring, availability, confirmation), misleading associations, false negatives.
3. **TRAPPED DDx** (2-3 credible alternatives). Per DDx: supporting elements AND discriminating elements that eliminate it.
4. **ANTI-SHORTCUT GATES.** Per gate: attempted shortcut, clinical consequence, correct step skipped.

## Phase 3 — Cross-Calibration (3 PARALLEL)

The adversarial heart. Each mind interrogates another's work, and this is where the self-confirming case breaks open.

- **Patron → Chercheur:** "Exams realistic? Tree = clinician reasoning or disconnected algorithm?"
- **Avocat → Patron:** "Gates truly discriminating? Rattrapage too generous?"
- **Chercheur → Avocat:** "Traps clinically founded? RH distinguishable by reasoning or by luck?"

## Phase 3.5 — Correction Loop (3 PARALLEL)

Re-dispatch each author with original material + received flags. "Integrate each flag. Return revised. Justify any rejected flag." A rejected flag is *argued*, never silently dropped.

## Phase 4 — Compliance Audit (GATE)

A single auditing thread verifies mechanically against 10 checks. This is a gate: non-compliance routes to 4.5 and never passes through.

1. **STRUCTURE:** Entry point (1 phrase, non-revealing), anamnesis complete (all tagged), physical exam (vitals + systems, exact values), all exams pre-filled, temporal evolution, gates numbered/scored with action/consequence/rattrapage, RH ≥2, DDx ≥2.
2. **CLINICAL COHERENCE:** Medically plausible end-to-end, values internally consistent, realistic timeline.
3. **PLAYABILITY:** Every info accessible via specific action, always possible to progress, solvable by a competent student.
4. **SCORING:** Total /20. Gates 50-60% (brutal: 65-70%), Dx 15-20%, DDx 10-15%, PEC 10-15%. Critical gates 2-3pts, non-critical ≥0.75pt.
5. **ANTI-SPOIL:** Entry point neutral, RH non-trivially debunkable, no obvious royal road.
6. **DIFFICULTY CONFORMITY** (see Calibration table).
7. **CALIBRATED NOISE:** Pool ≥1.5× in-case RÉVÉLABLE count, non-discriminating, plausible.
8. **GRADUATED RATTRAPAGE:** 3 levels per gate (R1/R2/R3).
9. **SCORE DISTRIBUTION:** Cross-verified against CHECK 4 percentages.
10. **ORIGINALITÉ:** Patient profile differs from source, presenting complaint differs, ≥2 novel gates, no narrative copied.

Output: "COMPLIANT" or corrections with rule violated + agent tag.

## Phase 4.5 — Correction Gate

Max 2 iterations. If still non-compliant → Orchestrator merges, fills gaps, marks `[ORCHESTRATOR OVERRIDE]`.

## Phase 4bis — Medical Fact-Check

Verify high-risk clinical elements against recognized standards. A human will be examined on this deliverable, so a factual error is a defect, not a cosmetic flaw:
- RH ↔ diagnosis associations
- Numerical thresholds (vitals, biology, scores)
- Gate actions = recognized standards of care

Results: VÉRACITÉ CONFIRMÉE / correction → Phase 3.5 / VÉRACITÉ NON CONFIRMÉE (exempt from student penalty).

## Phase 5 — Assembly & Sealing

Merge the three layers → order gates chronologically → verify barème = /20 → draft entry point (1 phrase, neutral) → output sealed case.

## Sealed Case Output Format

```
══════════════════════════════════
 DOSSIER PATIENT — [NOM FICTIF]
══════════════════════════════════

PORTE D'ENTRÉE
"[1 phrase — Patron's opening to student]"

IDENTITÉ: Nom, âge, sexe, contexte

ANAMNÈSE
→ [RÉVÉLABLE: "Depuis quand?"] Fièvre 3 jours, vespérale
→ [RÉVÉLABLE: "ATCD familiaux?"] Père diabétique
→ [SPONTANÉ] "J'ai mal au ventre"
→ [SI DEMANDÉ: "Voyage?"] Retour du Mali il y a 10j

EXAMEN PHYSIQUE
→ [RÉVÉLABLE: "Abdomen"] Défense FID, Blumberg +
→ [RÉVÉLABLE: "Constantes"] FC 110, TA 90/60, T 39.2°C, SpO2 97%

EXAMENS COMPLÉMENTAIRES
→ [RÉVÉLABLE: "NFS"] GB 18000, PNN 85%, Hb 13.2, Plq 280000
→ [RÉVÉLABLE: "CRP"] 180 mg/L
(Every exam = complete pre-written result)

RED HERRINGS
[RH1] Élément → oriente vers Y (FAUX). Discriminant: [détail]
[RH2] ...

DECISION GATES (/20)
GATE 1 — [Titre] (Xpts) [CRITIQUE/SECONDAIRE]
TRIGGER: [condition] · Attendu: [action] · Correct: [issue] · Manqué: [dégradation]
R1: [subtil] −1pt · R2: [explicite] −2pts · R3: [direct] → 0pts

DDx
DDx 1: [Diag] — Pour: [...] / Contre: [...]
Élimination active requise.

ÉVOLUTION POST-DIAGNOSTIC
[PEC attendue]

BRUIT CALIBRÉ (≥1.5× éléments RÉVÉLABLE)
BC1: "Le patient dit qu'il dort bien."
BC2: "Léger souffle fonctionnel connu."
BC3: "Créat 0.9 mg/dL (N<1.2)."

BARÈME /20
Gates 50-60% | Dx 15-20% | DDx 10-15% | PEC 10-15%
Gate 1: Xpts [CRITIQUE] · Gate 2: Xpts · ... · Dx: Xpts · DDx: Xpts · PEC: Xpts
BUDGET D'ACTIONS: [per DIFFICULTY]
══════════════════════════════════
```

## Calibration

| | standard | complex (défaut) | brutal |
|---|---|---|---|
| Diagnostic | 1 principal + 1 DDx | 1 principal + 3 DDx | polypatho + ≥3 DDx |
| Gates | 2-3 | 4-6 (≥2 critiques) | 6-8 (≥3 critiques, ≥2 séquencées) |
| Red herrings | 1 simple | 2-3 (≥1 mimant DDx) | ≥3 (≥1 imbriqué) |
| Patient | coopérant, typique | minimise/omet, ≥1 amélioration trompeuse | non-coopérant, dégradation immédiate |
| Budget actions | 20 | 15 | 10 |

## Hard constraints

- **TRINITY IS SEPARATE MINDS:** Chercheur, Patron, Avocat are distinct dispatched threads with real cross-review. Keep them distinct. One orchestrator simulating all three rebuilds the self-confirming case this stage exists to destroy.
- **CASE INTEGRITY:** Sealed file = authoritative source. Structure/gates immutable once sealed.
- **DIVERGENCE:** Case must differ from any source case in profile, complaint, and ≥2 gates. Verified Phase 4 CHECK 10.
- **GATE ENFORCEMENT:** Every gate has exactly 3 rattrapage levels (R1/R2/R3). Score ≥0 per gate.
- **SCORE INTEGRITY:** Total /20. Distribution verified Phase 4: Gates 50-60% (brutal 65-70%), Dx 15-20%, DDx 10-15%, PEC 10-15%.
- **CLINICAL REALISM:** Exact values, realistic timelines, internally consistent end-to-end. Fact-checked Phase 4bis.
- **RH FAIRNESS:** Distinguishable by solid reasoning, not luck. Target documented frequent errors.
- **CONTINUITY:** Always possible to progress. Errors carry weight but create zero dead ends.
- **BRUIT CALIBRÉ:** ≥1.5× RÉVÉLABLE count. Same texture as in-case content. Non-discriminating.
- **TRINITY REUSE:** Agent identities carried over from P5. Personalities and standards persist across stages.
- **PHASE A ONLY:** This skill produces the sealed `DOSSIER PATIENT`. Phase B (live exam) is a separate Notion agent reading the sealed dossier.

## Self-check (read it back before sealing)

- [ ] Did three separate minds actually build and cross-examine this, or did one voice play all three?
- [ ] Does every gate degrade the patient when missed, with R1/R2/R3 each costing more?
- [ ] Could the student solve this from a vignette he already saw, or does it provably diverge in profile, complaint, and ≥2 gates?
- [ ] Is it hard enough to find his cracks, yet graded so the right clinical core still scores?
- [ ] Does the barème sum to exactly /20 with the distribution intact?
