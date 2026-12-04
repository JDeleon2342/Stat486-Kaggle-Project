# Fast in Drills, Fast off the Snap? What Combine Sensor Tracking Says About Rookie Game Performance

*NFL Big Data Bowl 2027 · University Track · Jose De Leon, Rylan Van Komen, Nick Austin*

> **Draft status:** the numbers below come from our executed notebook (`combine_to_game_performance.ipynb`, run December 3, 2026). Before submitting: upload the notebook as a public Kaggle Notebook and attach it, upload the three figures from `outputs/`, and stay under 2,000 words and fewer than 10 tables or figures.

## Motivation

Teams already have the stopwatch: 40 time, 10-yard split, shuttle, three-cone, vertical, broad. The Combine's 10 Hz sensors record much more: how fast a player accelerates, how hard he stops, and how he moves through the position drills that never produce a single official number. The question for a front office is practical. **When we have the tracking, does it tell us anything about a rookie's regular-season play that the stopwatch does not?**

We test this for three position groups, using an in-game, tracking-based outcome for each that a coach would recognize:

| Group | In-game outcome (regular season) | Players |
|---|---|---:|
| Wide receivers and tight ends | **Separation at the moment of the throw** | 96 |
| Offensive linemen | **Peak pressure probability allowed** on pass plays | 74 |
| Defensive linemen | **Get-off time**, from snap to first movement | 85 |

## Data and football context

**Outcomes.** From `player_play.csv` we keep regular-season plays not nullified by penalty. A player needs at least 30 qualifying plays; the median is 216 to 542 by group.

Raw averages mostly measure where a player lines up rather than how well he plays:
- Tackles face edge rushers and allow more pressure than guards or centers (about 0.31 vs. 0.27 vs. 0.24 mean peak pressure probability).
- Interior defensive linemen get off the ball later than edge rushers (about 1.08 s vs. 0.97 s).
- A go route and a slant produce very different separation.

So we score **every play against the average for its context**: alignment for linemen, route and then alignment for receivers. Each player's outcome is his average over plays.

This adjustment matters. Defensive-lineman weight correlates 0.73 with raw get-off time but only 0.37 after adjustment, so about half the raw link was just "big interior tackles line up inside."

**Combine features.**
- **Traditional (12):** height, weight, hand, arm, wingspan, 40, 10-yard split, vertical, broad, three-cone, shuttle, bench.
- **Sensor tracking (21)**, engineered from `combine_tracking.csv` as one row per player, best attempt:
  - *40-yard dash:* tracked 10- and 40-yard times, yards covered in the first second, peak speed, peak acceleration, time to peak speed, distance to reach 90% of peak.
  - *Shuttle and three-cone:* peak speed, acceleration, deceleration, time moving. Partial recordings are removed.
  - *Position drills* (every player ran them): peak speed, acceleration and deceleration, each **z-scored within the drill** so a gauntlet and a pass-rush drill are comparable, then averaged per player.

As a check, the tracked 40 time agrees closely with the official one (r = 0.90 in our earlier analysis). The sensors measure what we think they measure.

## Methods

We compare two pipelines that differ only in their features:

- **Pipeline 1:** traditional Combine results only.
- **Pipeline 2:** traditional plus sensor-tracking features.

Both use XGBoost, kept shallow and regularized for samples under 100 (depth 2, 200 trees, learning rate 0.03, L2 = 5). XGBoost handles missing drills natively, so a player who skipped the three-cone is not imputed.

**Validation:** 5-fold cross-validation repeated 10 times, split by player, with identical folds for both pipelines and a group-average baseline. We report out-of-fold R² (0 = no better than guessing the group average).

To see *which* measurements translate, we also compute Spearman correlations between each measurement and each outcome. Because we test many measurements, we apply a Benjamini-Hochberg false-discovery correction within each group.

## Results

### 1. Adding sensor tracking does not make rookies more predictable

![Figure 1](outputs/fig1_r2_by_group_and_pipeline.png)

| Group | Baseline | Pipeline 1 (traditional) | Pipeline 2 (+ tracking) |
|---|---:|---:|---:|
| Pass catchers | -0.03 | 0.06 | 0.09 |
| Offensive line | -0.02 | -0.18 | -0.23 |
| Defensive line | -0.02 | -0.03 | -0.19 |

*Out-of-fold R², mean over 10 repeats.*

- **Pass catchers:** Combine data explains a small share of separation. Adding tracking nudges R² from 0.06 to 0.09, but Pipeline 2 has the lower error in only 6 of 10 repeats.
- **Linemen:** neither pipeline beats the group average out of sample. Adding tracking makes defensive-line predictions worse in 9 of 10 repeats.

### 2. Individual tracking measures do line up with game performance, especially for defensive linemen

![Figure 2](outputs/fig2_drill_translation_correlations.png)

Fifteen defensive-line measurements pass the false-discovery correction (q < 0.10), and **9 of the 15 are sensor-tracking features**. The strongest tracking links come from the *position drills*, not the 40:
- position-drill **acceleration** (rho = 0.37 with quicker get-off, q = 0.005);
- position-drill **top speed** (rho = 0.37, q = 0.005).

These match the best stopwatch links: 40 time 0.39, broad jump 0.39, vertical 0.38, adjusted for alignment.

For pass catchers:
- taller and heavier players earn less separation for the same route and alignment (rho -0.34 and -0.35);
- position-drill top speed goes with more separation (rho 0.26), but it does not survive the multiple-testing correction.

Nothing reaches significance for offensive linemen.

![Figure 3](outputs/fig3_best_tracking_feature_scatter.png)

### 3. Why strong correlations do not become predictions

For defensive linemen, many measurements correlate with get-off, but the model cannot predict it. The reason is that the measurements are largely **the same trait measured many ways**: explosiveness shows up in the 40, the jumps, and drill acceleration alike.

With 85 players and 33 correlated features, trees split that one signal into noise. Single, well-chosen tracking measures carry the information. The full feature set dilutes it.

## What a team can use

1. **Defensive line: use position-drill acceleration as a get-off screen.** Within-drill acceleration z-scores from the DL drills relate to regular-season get-off as strongly as the 40 or broad jump. They are also available for every prospect who works out, including those who skip the 40.
2. **Adjust for alignment before judging linemen.** Raw get-off and pressure numbers mostly reflect where a player lines up. Comparing a 3-technique to an edge rusher without adjustment is misleading.
3. **Do not add every tracking metric to a model.** At draft-class sample sizes, more correlated features hurt. One or two targeted tracking measures per position are the useful contribution.

## Limitations

- **Small samples.** Only 74 to 96 rookies per group have 30+ plays, and players who never saw the field are excluded.
- **Defensive backs are not covered,** because there is no clean per-player coverage outcome in the provided play data.
- **Outcomes are not adjusted** for opponent or scheme beyond route and alignment.
- **Limited agility-drill tracking.** Only about 30 players per group have three-cone or shuttle tracking.
- **Model settings are fixed, not tuned.** A low-dimensional model (one explosiveness composite) is our next test.

## Appendix: code and reproducibility

**Notebook:** [public Kaggle Notebook: link to be added]. It is the same code as `combine_to_game_performance.ipynb` in our repository: <https://github.com/JDeleon2342/Stat486-Kaggle-Project>.

**Run locally:**
```bash
uv sync
uv run jupyter nbconvert --to notebook --execute --inplace combine_to_game_performance.ipynb
```

On Kaggle, the notebook reads `/kaggle/input/nfl-big-data-bowl-2027` automatically. Seed 307, 5-fold x 10-repeat CV; all tables are written to `outputs/`.
