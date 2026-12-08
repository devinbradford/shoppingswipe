# Calibration round 1: results (pack `calibration-v2-1`; final 8 Dec 2026)

These are **real observations from three people** (the study lead and two outside raters) on CureAvo's own drawings. No store photos were used, and no model was involved.

**Privacy:** the raw exports (rater codes, timestamps, per-person answers) are kept privately and are **not** in this public repository. The committed record is the de-identified summary `data/vision-eval/labels-summary/calibration-v2-1.json`: vote counts per question, median times, and the report numbers.

Reproduce (needs the private raw exports in a local, git-ignored folder):

```bash
npm run vision:calibration -- --labels data/vision-eval/labels/calibration-v2-1
```

## Final result (8 Dec 2026): three independent raters

**Raters:**
- the study lead;
- one outside rater (first session only; a repeat session by the same person is excluded);
- a second outside rater who took the test alone.

Per-person answers stay private. Below are group results only. The 14 Nov numbers, which counted the repeat session as a separate person, are superseded.

| Check | Result | Gate |
| --- | --- | --- |
| Structure triplet agreement κ | **1.00** | ≥ 0.40 ✓ |
| Overall-look triplet agreement κ | **0.56** | ≥ 0.40 ✓ |
| 1–5 ratings α, structure / overall look | 0.60 / **0.32** | ≥ 0.60 for ratings to count. Overall-look ratings are **not** usable as a gate |
| Structure picks shape over colour | 100% | ≥ 80% ✓ |
| Overall look notices a finish change | 100% | ≥ 80% ✓ |
| Photography ignored (both questions) | 100% / 100% | ≥ 80% ✓ |
| Contrast pairs rated the expected way | 89% | ≥ 70% ✓ |
| Same answer for both on contrast questions | 73% | warn > 90% ✓ |
| Attention checks | all but one screen answered as expected | flagged (see below) |
| Ambiguous judgments | 1 of 30 | ≤ 20% ✓ |

**Attention-check flag (one screen).** On one "identical picture vs a different kind of furniture" screen, a rater answered "can't tell" instead of choosing the identical picture. Every other attention check and every judgment gate passed, so this reads as an unclear instruction, not inattention. **Decision:** keep all three raters. Next pack's instructions will add: *"If one option is the exact same picture, choose it."*

## What it tells us

1. **The structure question works:** perfect agreement among three independent people, and shape beat colour every time.
2. **The overall-look question works, with more personal variation:** κ 0.56, as expected for taste. People agree on finishes and ignore photography, but differ on how much colour matters. Overall look followed colour over shape about 37% of the time.
3. **The 1–5 overall-look ratings are too inconsistent between people** (α 0.32). Keep them as supporting information only. The triplets (pick the closer one) carry the evaluation.
4. **Finish leaks into "structure" slightly.** Add to the guidelines: *"If two pieces differ only in colour or finish, structure is Can't tell."*
5. **Two questions on one screen cost 1.41× one question** (indicative).

## Workload (measured; drawings are probably faster than real photos)

| Screen | Median time |
| --- | --- |
| Two-question triplet | 14 s |
| Two-question pair | 22 s |
| Same-thing check | 11 s |
| Attribute form | **56 s** |

At the reduced plan (300 triplets, 150 pairs, 80 same-thing, about 134 attribute forms each), that is **about 5 hours per rater**, and the attribute forms are half of it.

**Before the real-image round:**
- Cut the attribute form to 4–5 key fields (silhouette, visual weight, base, finish, wood tone).
- Or describe 100 products instead of 200.
- Then re-time on real photos.

## Previous (14 Nov) numbers, superseded

They counted a repeat session as a second person, so agreement was overstated. For the record: structure κ 1.00, overall look κ 0.87, ratings α 0.71 / 0.60.

## Limits of this round

- 17 screens of simple drawings test whether the instructions work, **not** how hard real catalog photos are. High agreement here is expected and doesn't predict agreement on real furniture.
- Two items were weak and will be fixed in the next pack:
  - **c08:** the "clear mismatch" shared the anchor's doors, rounding and colour.
  - **c17:** the attribute item was too small and thin to tell a plinth from a sled.

  Most raters said plinth, which was correct.
- These answers are about drawings only. They are never mixed with real-catalog labels and never used as model inputs.
