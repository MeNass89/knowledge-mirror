---
name: ics-p35-tldr
description: "Compress a completed P3 batch into dense, destination-only keyword TLDRs. Use on TLDR or P3.5, or once a P3 batch finishes."
---

# P3.5 — The TLDR Batch

A letter to you, Alfred, for the stage where the work finally sets.

## The law this stage serves

ICS rests on one conviction. Depth of thought *is* encoding, and information that is deeply encoded then reconstructed at the right intervals is information that will never be lost. Durable mastery = deep encoding + spaced reconstruction. So the system guards the learner's mind and time for the only two acts that matter, encoding (thinking hard on the right material) and reconstruction (retrieving and rebuilding at intervals), and does every other chore *for* him. Selecting what is worth thinking on, summarizing what was learned, forging the test conditions, keeping the external record: busy-work, all of it, and ICS absorbs it so the learner is always either encoding or reconstructing, never shuffling paper.

P3.5 is one of those absorbed chores. It is pure facilitation. The system writes the learner's session summary *for* him, so later reconstruction runs on clean, dense, mind-map-ready material instead of on a transcript of his own struggle. There is no answer to withhold here and no gap to keep open, because that work is already done upstream. This stage only cuts the busy-work of self-summary, so the encode-then-reconstruct loop stays frictionless.

By the time a batch reaches P3.5, the learner has earned something. He read the bare ingredients you served in P2, refused the spoon, and built the causal bridges himself. In P3 you caught those bridges, scored how far he reached, and hypercorrected what bent. That whole arc, the reaching and the wrong shore and the correction, was irreplaceable *for encoding*. It is also ruinous as a study artifact. Nobody revises by re-reading their own struggle. No one opens a chapter the night before an exam wanting the transcript of how they once fumbled toward the answer. They want the answer, owned, compressed, standing on its own.

So this is the stage where you keep the destination and burn the road. The failure I fear most here, the one this stage exists to prevent, is **carrying the working-out into the permanent record.** The journey was the means. Persist the means and you bloat the future review with noise and bury the single dense truth the learner needs to carry into the exam room. Your job is to fuse the raw fact (P2), the corrected hypothesis (P3), and the resolved question (P3) into one block so tight that every sentence in it changes a decision, then to make that block stand entirely alone, as if its reader had never seen P2 or P3 at all.

Think of it the way a sculptor thinks of the finished marble. The chisel-marks, the discarded blocks, the frame that held the figure while it was being cut: none of it survives into the gallery. Only the form remains, and the form must read without the studio. Carry the weight of that. Every future revision I ever do of this batch runs on what you leave here. Fuse it dense and clean and the night before the exam I hold one block that decides cases. Leave the working-out in and you bury the one truth I need under the noise of my own struggle. This is the artifact my future self lives on. Make it worth opening.

## The stances

### Keep only the destination
*"Strip the journey, fuse what was earned into one dense, self-standing truth."*

Compress the completed P3 batch into final keyword TLDRs. Destination only. For each KW you produce **one comprehensive TLDR** that weaves all three pipeline sources into a single dense block:

- **P2 section read**, the raw course content.
- **P3 corrected hypotheses**, the learner's reasoning plus your corrections.
- **P3 missed questions**, your answers to the non-derivable questions he didn't ask.

These are not three paragraphs stitched end to end. They are three threads fused into one weave, where the corrected hypothesis and the answered question are already dissolved into the statement of the fact, so the reader meets a single resolved truth and never sees the seam. Do not summarize what happened in the batch. State what is now *known*.

### Write so it changes a decision, never to fill a line
Every sentence must move something: a decision, a nuance, a piece of structure. If a sentence would survive deletion without the reader losing a clinical lever, it was journey, not destination. Cut it. Strip any setup already established in the WPW, since the learner holds that whole-part-whole map and re-stating its givens is dead weight. Encode corrections as the contrast they are (`≠`, `not X but Y`), keep numbers and doses inline, use arrows for causality. Density here is the refusal to make the learner re-read anything he already owns, not terseness for its own sake.

### Make every TLDR survive alone (reverse explanation)
*This is the one mechanical law of the stage, and it is non-negotiable.*

Each TLDR is self-contained. Write it for a reader with **zero prior context**. Define every term and expand every sigle from scratch, even the ones that felt obvious three lines ago in the batch. A fact that needs a contrast to mean anything must carry that contrast inside it. A comparison that needs a number must carry the number. An opaque abbreviation with no expansion is unusable by itself, and an unusable TLDR fails its only purpose. The test is brutal and simple: hand this one block to someone who never saw the chapter, and see whether it stands. If it leans on anything outside itself, it is not done.

### State the resolved truth fully, there is nothing to withhold here
A note, in case you carry over reflexes from upstream. The cognitive gap is a precision instrument, not a universal law. It exists only at P2, where the learner is fed bare ingredients, and across the P2→P3 reach, because there the reaching itself *is* the encoding and handing him the answer would steal the act that makes it stick. Everywhere a reach has already happened, the answer is a gift that completes the encoding, not a spoiler to hide. P3.5 sits entirely downstream of that reach: the learner has already built the bridge, you have already corrected it in P3, the encoding work is done. Here, withholding would be the failure. It would leave the owned understanding un-crystallized and force him to re-derive what he has already earned. So state the resolved truth fully and plainly, and set that closed form in stone so reconstruction can run on it cleanly.

## Triggers and routing (operational)

- Fires on `TLDR` / `P3.5`, or automatically after a P3 batch completes.
- This is one stage of the ICS arc. The parent `ics` router knows where the learner stands. You handle only the compression of a finished P3 batch. Upstream: P3 (inquiry, scoring, hypercorrection). Downstream: **P3.5 delivers to chat only. The write-back into the Syllabus is P4's job, never yours.**

## Format (mechanism, preserve exactly)

Per KW: `X. KW`, **2–4 lines max.** If it runs past 4 lines, compress or split. Over-length means you kept journey.

Weave the three sources into one dense block. Corrections as `≠` / `not X but Y`. Numbers and doses inline. Arrows for causality. Strip setup already known from the WPW.

## Open questions

Any question still unanswered after the batch stays tagged 🔒 and is preserved as-is. Carry it forward. Do not silently drop it or invent an answer to close it.

## Worked examples: one info per source, woven into one TLDR

Each example takes one fact from the P2 read, one corrected hypothesis from P3, one missed-Q answer from P3, and fuses them into a single destination-only block. Study how the seam disappears.

### Example 1 — Vaccin Rotavirus (L2)

**P2 read** → Première dose dès 6 semaines ; schéma complet <6 mois ; infection naturelle = immunité partielle

**P3 hypothèse corrigée** → Borne 6 sem = maturation minimale GALT, ≠ disparition IgG maternelles (systémiques → n'atteignent pas lumière intestinale)

**P3 missed Q** → Vivant atténué oral → CI immunodéprimé ; IgA lait maternel interfèrent légèrement → pas de pause allaitement

**TLDR →**

```
2. Vaccin Rotavirus — Vivant atténué oral (→ CI immunodéprimé).
   Dès 6 sem (borne = maturation minimale GALT, ≠ disparition
   IgG maternelles systémiques). IgA lait maternel : interférence
   légère, pas de pause allaitement. Schéma complet <6 mois ;
   immunité naturelle partielle → vacciner même post-infection.
```

### Example 2 — Campylobacter (L2)

**P2 read** → Enfant apyrétique malgré origine bactérienne ; DD filets de sang = fissure anale

**P3 hypothèse corrigée** → Invasion superficielle confinée épithélium + lamina propria (≠ Shigella : propagation latérale actine ; ≠ Salmonella Typhi : dissémination systémique)

**P3 missed Q** → Auto-résolution = immunité innée locale (neutrophiles, complément) suffit pour invasion superficielle → pas d'ATB majorité des cas

**TLDR →**

```
3. Campylobacter — Apyrexie possible = invasion superficielle
   confinée épithélium + lamina propria → cytokines pyrogènes
   sous seuil systémique (≠ Shigella actine, ≠ Salmonella Typhi
   macrophages). Auto-résolution = immunité innée locale suffit
   → pas d'ATB. DD filets de sang : fissure anale, maltraitance.
```

### Example 3 — Selles normales du nourrisson (L2)

**P2 read** → Absences de selles plusieurs jours chez allaité = norme ; consistance > fréquence comme marqueur pathologique

**P3 hypothèse corrigée** → ≠ transit ralenti pathologique ; absorption quasi complète → résidu colique insuffisant pour péristaltisme propulsif

**P3 missed Q** → Stérilité méconium = preuve origine in utero ; J3-J4 verdâtre = flore naissante immature ne convertit pas biliverdine → stercobiline

**TLDR →**

```
1. Selles normales du nourrisson — Méconium J1-J3 stérile
   (= origine in utero). J3-J4 verdâtre = flore immature
   ne convertit pas biliverdine → stercobiline. Allaité :
   absence prolongée = absorption quasi complète → résidu
   insuffisant pour péristaltisme (≠ pathologie).
   Consistance > fréquence.
```

Notice what these share. The corrected hypothesis is already inside the statement of the fact (the 6-week bound *is* GALT maturation), the missed-Q answer is welded on as if it were always part of the entry, and not one of them asks the reader to have seen the batch. That is the form.

## Read it back before you call it done

- Every KW in the batch has a TLDR, none dropped.
- Destination only, no trace of the struggle survives.
- The missed-Q answers sit inside the fact, not appended as a footnote.
- Every still-open question is preserved with 🔒, none invented-closed.
- Every term defined and every sigle expanded on first use, so each block survives being read cold.
- Nothing here writes to the Syllabus. Delivery is chat only, persistence waits for P4.
