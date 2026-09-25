# How Many People in the World Can Deadlift 315 / 405 / 495 / 585?

> **Superseded (July 2026):** the final harmonized model for all three lifts lives in
> [`../sbd_final`](../sbd_final). Deadlift numbers there match this model within rounding, and
> the final version adds the 95% confidence intervals this notebook computed but never printed.
> This README documents the model as originally published.

A data-driven estimate of how rare deadlift milestones actually are — across all 8.2 billion people on Earth. Companion model to [squat_model](../squat_model) — same methodology, same OpenPowerlifting data, applied to the deadlift.

The squat needs a rack. The bench needs a bench. The deadlift needs a barbell and a floor — it's the most universally accessible heavy lift, and "pick a heavy object off the ground" shows up constantly outside a gym: manual labor, military loading, farming, strongman training. A naive "gym-goers only" model undercounts who can actually pull heavy. This project tries to count everyone who plausibly could, without double-counting anyone, and reports the result with honest uncertainty rather than a single made-up number.

---

## TL;DR results

| Milestone | Total worldwide | 1 in X men | 1 in X women | % of male gym-goers | % of female gym-goers |
|---|---|---|---|---|---|
| **315 lbs** (3 plates) | ≈19.5M | 1 in 125 | 1 in ~5,650 | top 12.2% | top 0.27% |
| **405 lbs** (4 plates) | ≈5.1M  | 1 in 472  | 1 in ~40,700 | top 3.2%  | top 0.04% |
| **495 lbs** (5 plates) | ≈1.3M  | 1 in 1,799 | 1 in ~243,000 | top 0.84% | top 0.006% |
| **585 lbs** (6 plates) | ≈0.37M | 1 in 6,530 | 1 in ~1.2M   | top 0.23% | top 0.001% |

("Gym-goers" = the ~310M people worldwide estimated to do any resistance training, not just deadlifters.)

These are **medians from a 100,000-trial Monte Carlo simulation** — every number above has a 95% confidence interval in the notebook.

---

## Equivalent milestones across sexes

The reel format pairs milestones by equivalent rarity within each sex:

| Women | Men | Equivalent effort |
|---|---|---|
| 225 lbs (2 plates) | 315 lbs (3 plates) | ~top 2% women / ~top 12% men of gym-goers |
| 315 lbs (3 plates) | 405 lbs (4 plates) | ~top 0.3% women / ~top 3% men |
| 405 lbs (4 plates) | 495 lbs (5 plates) | ~top 0.04% women / ~top 0.8% men |
| 495 lbs (5 plates) | 585 lbs (6 plates) | ~top 0.006% women / ~top 0.2% men |

---

## Step 1 — Real data, properly cleaned

Same [OpenPowerlifting](https://www.openpowerlifting.org/) dataset as the squat model, this time pulling `Best3DeadliftKg`. Same three cleaning rules:

- **Raw or wraps only** — equipped lifts excluded.
- **Plausible range** — anything under 45 lbs or over 1100 lbs is a data-entry error (the deadlift's plausible upper bound is wider than squat's because the raw all-time record sits near 1100 lbs).
- **Deduplicated to one lift per lifter** — keeps each lifter's best recorded deadlift only.

After cleaning: **365,351 unique male lifters** (median 485 lbs) and **161,572 unique female lifters** (median 287 lbs).

## Step 2 — Why we don't use those numbers directly

485 lbs is the median for people who train specifically to peak for a sanctioned meet — not the average gym-goer. The model fits a **log-normal distribution** to the OPL data, then shifts the median down to normative gym-goer strength baselines and recalibrates sigma against realistic trained-lifter spreads.

## Step 3 — Three population pools, summed without double-counting

### Pool A — Gym barbell deadlifters
People in **10 world regions** who resistance train and specifically deadlift. Lift-adoption fractions sourced from IHRSA, CDC BRFSS, Eurobarometer, and AusPlay. Regional medians reflect local average bodyweight and training culture.

### Pool B — Non-gym strength athletes and manual laborers

Pool B has two sub-populations, both with their own overlap correction:

**B1 — Organized athletes (military, combat sports, rugby/football):**
- Source: IISS Military Balance 2023, FILA/UWW, IJF, World Rugby 2022 census, NFL/CFL/college estimates
- 78M raw → 56M net after removing those who also gym-deadlift (already in Pool A)
- Efficiency factor: 80% — the deadlift has no rack, no depth standard, no descending bar-path skill. Loaded carries and sport-specific hip strength transfer more directly than to the back squat.

**B2 — Manual laborers (new in v4):**
- Construction and mining workers, warehouse/dock/logistics workers, agricultural heavy-lifters
- Source: ILO 2023 heavy-work employment data
- 240M raw → 36M after filtering for adequate nutrition and regularly-handled load >40 kg → 33M net after 8% gym-overlap correction
- Efficiency factor: **85%** — the highest of any pool. Picking objects off the floor is structurally identical to a deadlift; the transfer from real-world lifting is direct. Grip and bar-specific setup still cost something on day one, hence not 100%.
- This pool primarily affects estimates at 315–405 lbs. At 495+ it contributes minimally — consistent with the idea that very heavy pulling requires specific training regardless of occupation.

**Combined Pool B: ~89M net non-gym athletes and laborers.**

### Pool C — Youth athletes (age 14–15)
Included for completeness. Adds thousands at higher milestones — a rounding error against Pools A and B.

## Step 4 — Monte Carlo simulation, not a single guess

**100,000 simulated trials.** Every uncertain parameter (lift rates, strength medians, distribution spread, Pool B sizes, overlap fractions) is independently redrawn per trial from its plausible range. Median of the 100,000 outputs is the headline number; 2.5th–97.5th percentile is the 95% CI.

## Step 5 — The denominator changes everything

Four denominators reported side by side:

- **All 8.2B humans** — most honest global framing
- **Able-bodied adults 16–70** (~4.67B)
- **Men 16–70** (~2.37B) and **Women 16–70** (~2.30B) separately
- **Gym-goers worldwide** (~310M) — most relatable for anyone who actually lifts

## Step 6 — Men vs. women

| | 315 lbs | 405 lbs | 495 lbs | 585 lbs |
|---|---|---|---|---|
| 1 in every **men** | 125 | 472 | 1,799 | 6,530 |
| 1 in every **women** | ~5,650 | ~40,700 | ~243,000 | ~1,236,000 |

The gap widens sharply with weight — at 585 lbs, men are roughly **190× more represented** than women among all adults.

## What would change the answer

- **The manual labor qualifying fraction (15%)** — the biggest new uncertainty in v4. A different assumption about what fraction of construction/warehouse/ag workers can plausibly hip-hinge 40+ kg loads materially changes the 315–405 estimates. The 15% figure is conservative; the true number could be higher in high-infrastructure regions or lower where under-nutrition limits raw strength.
- **The 85% vs. 80% barbell-efficiency split between B1 and B2** — B2 (manual labor) gets 85% because the movement pattern is more direct; B1 (sport athletes) gets 80%. Collapsing these to a single factor would be a simplification.
- **The 1.20× / 1.30× Pool A/B scaling factors** — documented assumptions about the deadlift-to-squat strength ratio, not independently re-derived from normative deadlift data.
- Everything else (regional lift-participation rates, sigma calibration, overlap fractions) carries the same uncertainty profile as the squat model.

---

## Files

- `deadlift_world_model.ipynb` — full analysis notebook, runnable end to end
- `requirements.txt` — Python dependencies
- `*.png` — generated charts: analysis figures and 9:16 portrait reel slides

### Reel slides (Instagram-safe zones applied)

| File | Content |
|---|---|
| `reel_00b_authority.png` | OPL distribution vs gym-goer baseline; Pool B rationale |
| `reel_pair_225w_315m.png` | Women 225 / Men 315 — count, % gym-goers, % of all [sex], 1-in-X |
| `reel_pair_315w_405m.png` | Women 315 / Men 405 |
| `reel_pair_405w_495m.png` | Women 405 / Men 495 |
| `reel_pair_495w_585m.png` | Women 495 / Men 585 |
| `reel_07_closer.png` | Summary + CTA |

## Running it

```bash
pip install -r requirements.txt
jupyter notebook deadlift_world_model.ipynb
```

First run downloads the OpenPowerlifting dataset (~200MB) and caches it locally as `opl_data.csv` (gitignored). If you already have it from the squat model, copy it here to skip the download.

## Caveats

- Models *current capability*, not potential with training.
- "Deadlift" = raw, conventional or sumo (OPL doesn't separate stances).
- Developing-region lift rates are the weakest inputs.
- 585 lbs is deep in the statistical tail — treat as an order-of-magnitude estimate.
- The manual labor pool (B2) is the newest and least independently verified component; see "What would change the answer" above.
