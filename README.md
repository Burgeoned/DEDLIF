# How Many People in the World Can Deadlift 405 / 495 / 585?

A data-driven estimate of how rare deadlifting 4, 5, and 6 plates actually is — across all 8.2 billion people on Earth. Companion model to [squat_model](../squat_model) — same methodology, same OpenPowerlifting data, applied to the deadlift.

The squat needs a rack. The bench needs a bench. The deadlift needs a barbell and a floor — it's the most universally accessible heavy lift, and "pick a heavy object off the ground" shows up constantly outside a gym: manual labor, military loading, moving, farming, strongman training. A naive "gym-goers only" model undercounts who can actually pull heavy. This project tries to count everyone who plausibly could, without double-counting anyone, and reports the result with honest uncertainty rather than a single made-up number.

---

## TL;DR results

| Milestone | Total worldwide | Men | Women | % of gym-goers |
|---|---|---|---|---|
| **405 lbs** (4 plates) | ≈4.38M | 1 in 548 | 1 in ~48,000 | 1.41% |
| **495 lbs** (5 plates) | ≈1.11M | 1 in 2,162 | 1 in ~302,000 | 0.36% |
| **585 lbs** (6 plates) | ≈0.29M | 1 in 8,199 | 1 in ~1.6M | 0.09% |

("Gym-goers" = the ~310M people worldwide estimated to do any resistance training, not just deadlifters.)

These are **medians from a 100,000-trial Monte Carlo simulation**, not single-point guesses — every number above has a 95% confidence interval in the notebook.

---

## Why the milestones are higher than the squat model

The squat model uses 315/405/495 lbs. This model uses 405/495/585 — one plate tier up — because raw deadlift typically runs ~15–25% above raw back squat for a trained lifter (longer effective range of motion advantage at lockout, no depth standard to hit). Using the same milestones for both lifts would have made deadlift look trivially more common than squat at the same number, which isn't an apples-to-apples comparison. Setting deadlift milestones a tier higher keeps the "how rare is this" framing comparable across lifts — see the expectation-flip slide (`reel_04b_vs_squat.png`) for the direct numbers.

## Step 1 — Real data, properly cleaned

Same [OpenPowerlifting](https://www.openpowerlifting.org/) dataset as the squat model, this time pulling `Best3DeadliftKg`. Same three cleaning rules:

- **Raw or wraps only** — equipped lifts excluded.
- **Plausible range** — anything under 45 lbs or over 1100 lbs is a data-entry error (the deadlift's plausible upper bound is wider than squat's because the raw all-time record sits near 1100 lbs, well above the raw squat record).
- **Deduplicated to one lift per lifter** — same rationale as the squat model: prolific competitors oversample the strong end of the distribution.

After cleaning: **365,351 unique male lifters** (median deadlift 485 lbs) and **161,572 unique female lifters** (median deadlift 287 lbs).

## Step 2 — Why we don't use those numbers directly

Same correction as the squat model: 485 lbs is the median for people who train specifically to peak for a sanctioned meet, not "the average person." The model fits a **log-normal distribution** to the OPL data, then shifts the median down to normative gym-goer strength data and tightens sigma against a calibrated, realistic range rather than using the inflated raw OPL spread.

## Step 3 — Three population pools, summed without double-counting

### Pool A — Gym barbell deadlifters
People in **10 world regions** who resistance train and specifically deadlift. Compared to the squat model, the deadlift-adoption fraction among trainers is bumped modestly higher for both sexes — the deadlift needs no rack or bench, just a bar and plates, so it has a lower equipment barrier than the back squat (offset somewhat by lifters who avoid it over back-injury concerns). Regional medians are scaled to **1.20×** the squat model's gym-goer medians, reflecting the typical raw deadlift-to-squat ratio for trained lifters.

### Pool B — Non-gym strength athletes
People with real pulling/posterior-chain strength who never specifically trained a competition deadlift: **manual laborers (construction, warehousing, farming, logging), military personnel, strongman-adjacent athletes, combat sports athletes, and team-sport athletes with structured S&C.** Two corrections, both adjusted from the squat model:

- **80% barbell-efficiency factor** (vs. the squat model's 70%) — the deadlift has a much lower technical barrier than the back squat: no bar path under load, no depth standard, no bracing-while-descending skill. Picking something heavy off the floor transfers more directly from real-world lifting than a barbell back squat does, so the efficiency discount is smaller. Still conservative — grip and bar-specific setup still cost something on day one.
- **Overlap correction** — same regional overlap-fraction logic as the squat model (gym infrastructure access, not lift-specific), since it estimates the fraction of Pool B who *also* train in a gym and are already captured in Pool A.

Pool B medians are scaled to **1.30×** the squat model's non-gym athlete medians — a larger bump than Pool A's 1.20×, because non-gym pulling strength (manual labor, loaded carries) transfers to a barbell deadlift more directly than non-gym leg strength transfers to a barbell back squat.

### Pool C — Youth athletes (age 14–15)
Same structure as the squat model — included for completeness, adds on the order of thousands of people, a rounding error against Pools A and B.

## Step 4 — Monte Carlo simulation, not a single guess

Identical methodology to the squat model: **100,000 simulated trials**, every uncertain parameter independently redrawn per trial from its plausible range, median of the outputs as the headline number, 2.5th–97.5th percentile as the 95% CI.

## Step 5 — The denominator changes everything

Same four denominators as the squat model: all 8.2B humans, able-bodied adults 16–70, men/women 16–70 only, and gym-goers worldwide (~310M, itself a Monte Carlo estimate).

## Step 6 — Men vs. women

| | 405 lbs | 495 lbs | 585 lbs |
|---|---|---|---|
| 1 in every **men** | 548 | 2,162 | 8,199 |
| 1 in every **women** | ~48,000 | ~302,000 | ~1,632,000 |

## Step 7 — Deadlift vs. squat: the expectation flip

Gym intuition says deadlift should crush squat in raw participation, since pulling something off the floor is a movement almost everyone has done in some form. The model says otherwise once the milestones are set a tier apart: deadlift 405 (4.38M) is actually *less* common than squat 315 (5.43M), deadlift 495 (1.11M) edges out squat 405 (0.99M), and deadlift 585 (0.29M) is moderately more common than squat 495 (0.19M). More people *can* pull heavy — but the bar moves up to match, and the comparison ends up closer than either intuition suggests. See `reel_04b_vs_squat.png`.

---

## What would change the answer

Same caveats as the squat model, plus two deadlift-specific ones:

- **The 1.20× / 1.30× scaling factors** — these are documented assumptions about the typical deadlift-to-squat strength ratio for trained lifters and the relative carryover of non-gym strength, not independently re-derived from normative deadlift data the way the squat model's NSCA-calibrated medians were. If you have better deadlift-specific normative sourcing, this is the place to push back.
- **The 80% vs. 70% barbell-efficiency factor for Pool B** — directly scales Pool B's contribution; a different assumption about how directly manual-labor/loaded-carry strength transfers to a competition-style deadlift changes this materially.
- Everything else (regional lift-participation rates, sigma calibration, overlap-correction fractions) carries the same uncertainty profile as the squat model.

---

## Files

- `deadlift_world_model.ipynb` — the full analysis notebook, runnable end to end
- `requirements.txt` — Python dependencies
- `*.png` — generated charts: standard landscape analysis figures plus 9:16 portrait slides formatted for short-form video

## Running it

```bash
pip install -r requirements.txt
jupyter notebook deadlift_world_model.ipynb
```

First run downloads the OpenPowerlifting dataset (~200MB) and caches it locally as `opl_data.csv` (gitignored — not included in this repo, regenerates automatically). It's the same dataset the squat model uses — if you already have `opl_data.csv` from that project, you can copy it here to skip the download.

## Caveats

- Models *current capability*, not potential with training.
- "Deadlift" = raw, conventional or sumo deadlift specifically (OPL doesn't separate stances in this column).
- Developing-region lift rates are the weakest inputs in the model.
- 585 lbs is deep in the statistical tail of a fitted distribution; treat it as an order-of-magnitude estimate.
- The 1.20×/1.30× squat-to-deadlift scaling factors are the newest, least independently verified part of this model — flagged above.

See the notebook's appendix (final markdown cell) for the full regional assumptions table and data sourcing.
