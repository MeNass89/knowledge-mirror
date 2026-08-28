# QOVES (Male) — Changelog

> Surgical, additive-only edits. Original male content (sex-keyed numbers, structural sections) is never modified.

---

## 2026-05-17 — Cross-pollination from QOVES-female

12 cross-sex injections across 9 files. All additions marked with `<!-- cross-sex -->` HTML comment, sex-labeled at source, and additive only (no modification of existing male content or male-keyed numbers like gonial 120-130° or 10-12% BF). Three "See also (cross-sex inputs)" cross-reference sections appended to files with ≥2 injections.

**Files touched (9):**
- `topics/beauty-science.md` — Roder et al. female mate-choice copying + 2015 tipping study; Gallup & Fedick universal-at-extremes
- `topics/female-gaze.md` — Date-down structural asymmetry section (baseline, age gradient, stated-priority asymmetry)
- `topics/eyes-brows-midface.md` — Medial-brow over-tweeze 1.4mm aging warning; Pazhoohi & Kingstone lash inverted-U (~1/3 eye width)
- `topics/skincare-and-dark-circles.md` — Skin Homogeneity master-variable callout (Matsuo/Mateu et al.); bakuchiol retinoid-substitute note
- `topics/anti-aging.md` — "Don't pre-empt the process" buccal-fat-removal warning under Age-Related Fat Loss
- `protocols/optimization-tiers.md` — Clean Boy / less-is-more principle (subtract before adding)
- `topics/style-and-color-theory.md` — Conformity Audience Calibration (men's vs women's evaluation asymmetry)
- `topics/hair-and-hair-loss.md` — Swami & Barrett blonde myth (approach signal ≠ rated attractiveness)
- `topics/glow-up-protocol.md` — Hierarchy of effort (skip from bottom up, not top down)

**Follow-up edit (same day) — `_master-summary.md`:** 3 cross-sex principles promoted to Key Counterintuitive Findings — universal-beauty-over-local-standards (Gallup & Fedick), Conformity Audience Calibration (women reward conformity, men reward differentiation), and Clean Boy (subtract before adding). User-validated as net new vs already-known.

**Locate all injections:**
```
grep -rn "<!-- cross-sex -->" /Users/the learner/Library/Mobile\ Documents/iCloud~md~obsidian/Documents/clawd/QOVES/
```

---

## 2026-07-02 — Channel catch-up (since 2026-05-17 full-coverage snapshot)

Additive transcript ingest of new uploads since the last full-coverage pass. Fetched via yt-dlp auto-subs; each video → raw `transcripts/<id>_<title>.en.srt` + deduped `transcripts-clean/<id>.txt`.

**16 new transcripts committed** (~3.7K words — mostly shorts):

- `0Kr71jsRDjM` — The Unapprochable Face (163w)
- `5p82vv7imvE` — Beard Mistakes Men Make (122w)
- `8kf6RJmm5UM` — Why rich people end up attractive (and attractive people end up rich) (786w)
- `99wTNPe9its` — Here’s what your neck measurements tells us about you (298w)
- `CBax78emLrM` — How to style a round face in women (200w)
- `D0lfVKrim5A` — How the philtrum can totally change your face (225w)
- `JO06RM8sb5k` — Why do some faces look attractive but boring? (200w)
- `JViULA1B3HU` — Cute vs Hot Eyes (186w)
- `KKE7nIAvefs` — Are Men or Women Objectively Better Looking? (178w)
- `RlP0qWXAx80` — Why women date guys who look like their dad (186w)
- `V54UCPEEIcA` — Crazy Eyes Are Real (218w)
- `W0fj6wlwjAc` — What Makes Malaysian Men’s Faces So Attractive? 🇲🇾 (264w)
- `ZGFbDbwtf5c` — Why The Lips Make or Break the Face (239w)
- `djzBhs8MKKM` — Which Eyebrows Do You Find Most Attractive? (209w)
- `hanXAAjzxcI` — What Drinking Does to the Face (151w)
- `l3VTJZgXUFU` — How body fat levels change the face (116w)

**All 3 new LONG-FORM captured** (the learner's steer mid-session: *QOVES catch-up = long-form only; already-done shorts kept but not chased further*):
- `8kf6RJmm5UM` — Why rich people end up attractive (786w, YouTube captions) ✓
- `ozHWUhixf3k` — What Makes The Ideal Jaw? | What Makes A Face Attractive Ep. 4 (1.5K w, **whisper base.en** — no captions exist) ✓
- `Mu-9u9Ju2s0` — QOVES Beauty Podcast Ep.8 | The 'Unattractive Tax' In The Absence Of Physical Attraction (6.2K w, **whisper base.en** — captions existed but subtitle endpoint HTTP 429-throttled all session) ✓

Whisper-derived files carry a `<!-- source: whisper base.en … -->` provenance marker on line 1.

**Shorts:** 16 short-form transcripts committed (auto-subs, ~3.7K words, listed above); ~25 caption-less shorts skipped (no narration / no en auto-captions) and not pursued per the long-form-only steer.

**Note:** `_manifest.json` (408-entry curated snapshot) was already a partial index — the 704 transcript files exceed it. This catch-up follows the transcript-file pattern; no manifest surgery. Rich topic-doc re-distillation (quality scores, topic tagging, the 16 topic docs) NOT run for these — deferred as a separate distillation pass.

---

## 2026-07-02 — Integration of the catch-up long-form into the topic docs ("ce qui change côté QOVES")

The transcript-ingest above left the 3 new long-form videos as raw text. This pass **integrates** their genuinely-new findings into the topic docs (additive-only, marker `<!-- catch-up 2026-07-02 -->`), and promotes the 3 highest-leverage findings to the master summary. No existing content or sex-keyed numbers modified.

**Files touched (4):**
- `topics/jaw-and-lower-third.md` — new section *"The Jaw as a Direct Health Signal, and the Pretty-Boy Paradox"* (Ideal Jaw Ep.4, `ozHWUhixf3k`): jaw as the one *direct* health signal (recession → malocclusion → sleep apnea/TMJ); the nasion recession threshold; the ~128°/126° M/F ramus figure **flagged against** the doc's existing Sidhu 110-125° aesthetic gonial range (aesthetic optimum vs average/health ceiling — *not* the same measurement); the n≈800 survey (square-short-face wins, bigonial width + mouth-breather maxilla-sag, square jaw = max bite force); the **Pretty-Boy Paradox** (side-profile winner #12 was a lower-ramus feminine jaw beating the average masculine 128° #15 — only recession is a unanimous loss); the soft-diet → alveolar-remodeling secular malocclusion trend. +4 Quick-Reference rows.
- `topics/beauty-science.md` — new block *"The beauty ↔ wealth feedback loop"* (rich→attractive, `8kf6RJmm5UM`): Hamermesh & Biddle premium (+5% / −5-10%, plainness penalty larger); the money→beauty reinvestment (top quintile ~4× personal-care spend) + Geronimus weathering; the genetic ratchet (50-70% heritability + assortative mating → compounds across generations).
- `topics/female-gaze.md` — new §6.5 *"The Unattractive Tax & the Hard-vs-Soft Threshold"* (Beauty Podcast Ep.8, `Mu-9u9Ju2s0`): women's **hard** vs men's **soft** attraction threshold (White/Jonason/Al-Shawaf, "physical attraction cannot be negotiated"); men-qualify / women-disqualify (error management theory + loss aversion); the **unattractive tax / inverse halo** (deal-breakers taxed parabolically harder on the unattractive; Jonason/Garcia/Webster); deal-breaker rankings (laziness ~72%, disheveled ~71%, needy ~69%…); stated-vs-empirical honesty gap (mother-daughter study); individualist/collectivist moderation; replaceability/power-imbalance thesis. +3 sources.
- `_master-summary.md` — 3 findings promoted to **Key Counterintuitive Findings**: the hard-vs-soft attraction threshold + parabolic unattractive tax; the pretty-boy jaw paradox (only recession is a unanimous loss); the compounding beauty↔wealth loop.

**Ce qui change côté QOVES — the deltas that actually shift the doctrine:**
1. **Attraction is a *gate*, not a *score* — and the gate is hard for women.** The pre-existing docs modelled attractiveness as an additive pillar-sum. Ep.8 reframes the female evaluation as *threshold-first* (clear the minimum, then rank). This makes "remove your disqualifiers" (grooming, leanness, conscientiousness) mechanically higher-ROI than adding marginal structural points — and gives the [[glow-up-protocol]]/[[protocols/optimization-tiers]] their sharpest ordering rule yet.
2. **The jaw doctrine loses its "more masculine = better" tilt.** The n≈800 survey shows the *winning* jaw can be a lower-ramus "pretty-boy" one; the only universal loss is **recession**. This aligns the jaw page with the vault's standing "manly ≠ handsome" thesis and correctly demotes ramus-maxxing while promoting recession-fixing (now framed as a *health* intervention first).
3. **A quantified honest discrepancy is now on the record** — the ~128° figure vs Sidhu 110-125°, flagged rather than silently reconciled, so the next reader inherits the tension instead of a false certainty.
4. **Pretty privilege gains a mechanism and a direction** — no longer a static "attractive people get more," but a *compounding bidirectional loop* (beauty↔wealth) enterable from either node, which reframes appearance spend as an investment with a halo-mediated financial return, not a cost.

**Locate all catch-up injections:**
```
grep -rn "<!-- catch-up 2026-07-02 -->" ingest/QOVES/
```

**Also wired:** the SpoonFedStudy synthesis (`hobbies/health/focus-productivity/spoonfedstudy/_findings.md`, added same day) now carries the explicit **QOVES↔SpoonFed bridge** — QOVES = *what* the optimised face is; SpoonFed = the discipline/dopamine/habit engine for *actually maintaining it*.
