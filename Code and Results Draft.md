## Checkpoint: Code-and-Results-Complete Draft

**Team:** Jose De Leon, Rylan Van Komen, Nick Austin
**Route:** B (Kaggle competition, two pipelines)
**Date:** December 3, 2026

### Links

| What | Where |
|---|---|
| **Main notebook (this draft)** | [`combine_to_game_performance.ipynb`](combine_to_game_performance.ipynb). Runs both pipelines end to end, from the raw competition CSVs to the prediction files, and is saved with all outputs. |
| Results tables | [`outputs/cv_metrics_by_group.csv`](outputs/cv_metrics_by_group.csv), [`outputs/paired_pipeline2_vs_pipeline1.csv`](outputs/paired_pipeline2_vs_pipeline1.csv), [`outputs/drill_translation_correlations.csv`](outputs/drill_translation_correlations.csv), [`outputs/outcome_summary.csv`](outputs/outcome_summary.csv), [`outputs/feature_coverage_by_group.csv`](outputs/feature_coverage_by_group.csv), [`outputs/pipeline2_gain_importance.csv`](outputs/pipeline2_gain_importance.csv) |
| Figures | [`outputs/fig1_r2_by_group_and_pipeline.png`](outputs/fig1_r2_by_group_and_pipeline.png), [`outputs/fig2_drill_translation_correlations.png`](outputs/fig2_drill_translation_correlations.png), [`outputs/fig3_best_tracking_feature_scatter.png`](outputs/fig3_best_tracking_feature_scatter.png) |
| Pipeline prediction files | [`outputs/pipeline1_predictions.csv`](outputs/pipeline1_predictions.csv), [`outputs/pipeline2_predictions.csv`](outputs/pipeline2_predictions.csv) |
| Environment | [`pyproject.toml`](pyproject.toml) and [`uv.lock`](uv.lock); `xgboost` and `nbconvert` are now locked dependencies |
| Kaggle Writeup draft | [`Kaggle Writeup Draft.md`](Kaggle%20Writeup%20Draft.md) |
| Earlier work | [`kaggle_pipeline.ipynb`](kaggle_pipeline.ipynb) (first pipeline, career starts), [`working_investigation_python.ipynb`](working_investigation_python.ipynb) and [`Evidence and Interpretation.md`](Evidence%20and%20Interpretation.md) (XGBoost, career starts) |

### What changed since the last checkpoint

The last checkpoint predicted **career games started**. That measures how much a player was used, not how he played. Kaggle's first pass/fail requirement is that the analysis links Combine **sensor tracking** to **regular-season game performance**, so this draft switches to in-game, tracking-based outcomes from `player_play.csv`. The outcomes cover regular-season plays not wiped out by penalty, and a player needs at least 30 qualifying plays:

| Position group | Players | In-game outcome | Better |
|---|---:|---|---|
| Pass catchers (WR/TE) | 96 | separation at the moment of the throw, vs. the average for the same route and alignment | higher |
| Offensive line | 74 | peak pressure probability allowed, vs. the average for the same alignment (T/G/C) | lower |
| Defensive line | 85 | get-off time off the snap, vs. the average for the same alignment (edge/interior) | lower |

The alignment adjustment matters. Without it, the outcome mostly measures where a player lines up: tackles allow more pressure than guards, and interior linemen get off the ball later than edge rushers. For example, defensive-lineman weight correlates 0.73 with raw get-off time but 0.37 after adjustment (notebook Section 6).

**The two pipelines:**
- **Pipeline 1 (traditional):** XGBoost on 12 official Combine results.
- **Pipeline 2 (sensor-enhanced):** the same model and settings, plus 21 features from `combine_tracking.csv`. These cover the 40 (tracked splits, first-second burst, peak speed and acceleration), the shuttle and three-cone (peak speed, acceleration, deceleration, time moving), and position drills (within-drill z-scores of peak speed, acceleration and deceleration).

**Shared settings:**
- `max_depth=2`, 200 trees, `learning_rate=0.03`, `reg_lambda=5`.
- Validation is 5-fold CV repeated 10 times, with player-level splits and identical folds for every model within a group.

### Main result

**1. Adding sensor tracking does not improve prediction of in-game performance**, and only pass catchers are predictable at all (notebook Section 5, Figure 1):

| Group | Baseline R² | Pipeline 1 R² | Pipeline 2 R² | P2 lower MAE than P1 |
|---|---:|---:|---:|---:|
| Pass catchers | -0.029 | **0.063** | **0.085** | 6/10 repeats |
| Offensive line | -0.020 | -0.178 | -0.226 | 4/10 |
| Defensive line | -0.024 | -0.032 | -0.192 | 1/10 |

(R² is out-of-fold, mean over 10 repeats; 0 means as good as predicting the group average.)

- **Pass catchers:** both pipelines beat the baseline. Pipeline 2 adds 0.022 R², but it wins only 6 of 10 repeats, which is within noise.
- **Linemen:** neither pipeline beats predicting the average.

**2. Individual tracking measurements do track game performance for defensive linemen** (Section 6, Figure 2):
- Across all three groups, 17 measurements pass a Benjamini-Hochberg correction at q < 0.10. Fifteen are for defensive linemen, and 9 of those 15 are tracking features.
- Position-drill **acceleration** and **top speed** (each rho = 0.37 in the "better" direction, q = 0.005) go with quicker get-off as strongly as the best stopwatch numbers: 40 time 0.39, broad jump 0.39, vertical 0.38.
- For pass catchers, taller and heavier players get less separation (rho -0.34 and -0.35). Position-drill top speed goes with more separation (rho 0.26, p = 0.011), but that does not survive the correction (q = 0.12).
- Nothing reaches significance for offensive linemen.

**Interpretation:** the tracking signal that exists is one shared "explosiveness" trait that the stopwatch already captures. With 74 to 96 players and 33 to 34 features, XGBoost spreads that one signal across many correlated features and overfits. That is why strong single correlations for defensive linemen do not turn into out-of-sample prediction.

### Known gaps

1. **Overfitting at this sample size.** XGBoost settings are fixed, not tuned. A low-dimensional model (one composite explosiveness score, or a regularized linear model on 3 to 5 features) is the next thing to test against the same folds.
2. **Coverage and selection.** Only 255 of 510 players have 30+ qualifying plays, so players who never got on the field are excluded. Defensive backs are not covered because `player_play.csv` has no clean per-player coverage outcome. Only 27 to 34 players per group have three-cone tracking.
3. **Outcome noise and context.** Outcomes are unweighted averages per player. Opponent, team scheme, and play type beyond route and alignment are not adjusted for. Route and alignment averages are computed on all players' plays, not inside each CV fold; this centers the outcome but does not use any player's features.
4. **Tracking-feature quality.** The tracked clock starts at the first recorded frame, after the player is already moving. 12 partial shuttle and three-cone recordings (8 shuttle, 4 three-cone) were dropped by a minimum-duration rule.
5. **Kaggle entry not submitted yet.** The Writeup is a draft and will be submitted by one team member for the final project (see below).
6. **Figure polish.** In Figure 3, a long y-axis label slightly overlaps the figure title.

### Exact setup and run commands (committed uv environment)

**Setup** (once):

```bash
git clone https://github.com/JDeleon2342/Stat486-Kaggle-Project.git
cd Stat486-Kaggle-Project
uv sync                      # builds .venv from pyproject.toml + uv.lock (Python >= 3.13, includes xgboost and nbconvert)
brew install libomp          # macOS only: XGBoost needs the OpenMP runtime
```

**Data:**
- Download the competition CSVs from the [Data tab](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data) into `data/`. You must have joined the competition.
- The notebook reads `combine_results.csv`, `players.csv`, `games.csv`, `combine_tracking.csv` and `player_play.csv`.
- `data/` is in `.gitignore` and is not committed.

**Run** (about 1 to 2 minutes; regenerates every file in `outputs/` and saves results into the notebook):

```bash
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1200 combine_to_game_performance.ipynb
```

Versions in the run: Python 3.14, pandas 3.1.1, numpy 2.5.4, scipy 1.18.1, scikit-learn 1.9.1, xgboost 3.4.1, matplotlib 3.11.2. Seed `RANDOM_STATE = 307`.

**Earlier pipelines** (career-starts outcome), same environment:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace kaggle_pipeline.ipynb
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1200 working_investigation_python.ipynb
```

### Kaggle submissions

**Competition format:**
- The NFL Big Data Bowl 2027 is a **write-up hackathon**, not a leaderboard competition. There is no test set or score.
- A valid entry is a **Kaggle Writeup** (at most 2,000 words, fewer than 10 tables or figures) with a **public Kaggle Notebook** attached.
- Each team submits **one** entry, due January 6, 2027.

**Our plan:**
- As approved by our instructor, one team member will submit the team's entry for the final project.
- For this checkpoint, our two "submissions" are the two pipelines' prediction files. Both are committed and regenerated by a single command:

| Submission | File | Command that generated it |
|---|---|---|
| Pipeline 1 (traditional Combine results) | [`outputs/pipeline1_predictions.csv`](outputs/pipeline1_predictions.csv) | `uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1200 combine_to_game_performance.ipynb` |
| Pipeline 2 (traditional + sensor tracking) | [`outputs/pipeline2_predictions.csv`](outputs/pipeline2_predictions.csv) | same command (both pipelines run in the same notebook on identical folds) |

**Each file contains:**
- one row per player (255 players);
- the actual regular-season outcome;
- the out-of-fold prediction, averaged over 10 CV repeats, so no player is predicted by a model that saw him.

**Kaggle entry:** the draft write-up is [`Kaggle Writeup Draft.md`](Kaggle%20Writeup%20Draft.md). The notebook reads `/kaggle/input/nfl-big-data-bowl-2027` automatically, so it can be attached as the public Kaggle Notebook without changes.

### Next steps

1. Test a low-dimensional model (composite explosiveness score or ridge regression) against the same folds.
2. Add a defensive-back outcome.
3. Upload the notebook as a public Kaggle Notebook and submit the Writeup (one team member) before January 6, 2027.
