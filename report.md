# Fast in Drills, Fast off the Snap?

**Does Combine sensor tracking predict how NFL rookies play?**

STAT 486 Final Project

Route B (Kaggle: NFL Big Data Bowl 2027\) Team: Jose De Leon, Nick Austin, Rylan Van Komen&nbsp;

Code: [https\://github.com/JDeleon2342/Stat486-Kaggle-Project](https://github.com/JDeleon2342/Stat486-Kaggle-Project·)

Kaggle entry: [https\://kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/fast-in-drills-fast-off-the-snap](https://kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/fast-in-drills-fast-off-the-snap·)

Setup and run steps: [https\://github.com/JDeleon2342/Stat486-Kaggle-Project/blob/main/README.md](https://github.com/JDeleon2342/Stat486-Kaggle-Project/blob/main/README.md)

![Card image](outputs/kaggle_card_image.png)

---

## 1\. Our question and data

The NFL Combine is a huge event put on to establish metrics for rookies to evaluate their performance and try to form an opinion about how well they will do in the NFL and how they will perform under certain scenarios. However these metrics are more or less timed events that have a certain threshold set by coaches that a player has to be under to show potential. However this leads to many characteristics that can be missed or overlooked from this. More recently, sensor-based tracking has provided another way to evaluate athletes by capturing details about their movement during Combine drills that traditional measurements may not fully capture.&nbsp;&nbsp;

Thus sparked our question; Can NFL Combine measurements and sensor tracking data help predict how successful rookies will be in the NFL? We felt deep interest in this topic and felt it was a pretty cool and maybe difficult topic to tackle. We were mostly interested in the translation of analytics and machine learning into sports and its success.&nbsp;

Our project used data provided through the NFL Big Data Bowl 2027 Kaggle competition, hosted by the National Football League. The competition provided several datasets connecting NFL Scouting Combine performance with subsequent NFL game performance. We primarily worked with four files:

* **`combine_results.csv`:** Contains traditional NFL Combine measurements, including physical measurements and athletic testing results.  
* **`combine_tracking.csv`:** Contains sensor-based tracking information collected during Combine drills. These measurements provide information about how players move throughout each drill, rather than only recording the final result.  
* **`player_career_successes.csv`:** Contains career performance measures, including games played, games started, and career statistics.  
* **`player_play.csv`:** Contains player-level information from individual NFL plays, providing additional context about players' on-field performance.

Together, these datasets allowed us to examine the relationship between players' physical and athletic performance at the Combine and their subsequent performance in the NFL.

The meaning of an observation varied depending on the dataset. In `combine_results.csv` and `player_career_successes.csv`, each row represents an individual player. In `combine_tracking.csv`, each row represents a recorded tracking observation of a player during a Combine drill, with sensor measurements recorded throughout the attempt. In `player_play.csv`, each row represents an individual player's participation in a particular NFL play.

Because the datasets use different levels of observation, we needed to connect them using player identifiers. This allowed us to associate Combine measurements and tracking information with the corresponding players' professional performance.

We accessed our data through the Kaggle competition after joining the competition. The total file sizes was around 2.31 GB so we had to be mindful of what we downloaded and space for the data.

Before building our models, we explored the datasets to understand their dimensions, missing values, and ability to be connected through player identifiers. We found that the datasets varied considerably in size and completeness.

Our initial inspection found:

* `combine_results.csv` contained 510 rows and 18 columns, with 1,289 missing values.  
* `combine_tracking.csv` contained 463,189 rows and 14 columns, with no missing values detected.  
* `player_career_successes.csv` contained 510 rows and 9 columns.  
* The player-level datasets did not always contain matching records for every player. We were able to match 497 of the 510 players in our player-play data to the corresponding player records.

These differences were important when preparing the data for analysis. In particular, missing values in the Combine measurements and incomplete player matches limited the amount of information available for certain players. Additionally, the tracking dataset contained many more observations than the player-level datasets because it recorded movement throughout individual drills rather than summarizing each player in a single row.

As a result, we had to account for differences in data structure and availability when combining datasets and preparing our modeling inputs. These limitations also meant that our analysis could not necessarily represent every player equally.

## 2\. What we did

We developed two modeling pipelines to investigate whether sensor tracking data improves predictions of rookie NFL performance. Both pipelines use XGBoost, but differ in the features they include. Pipeline 1 uses traditional Combine measurements, such as the 40-yd dash, vertical jump, broad jump, and shuttle. Pipeline 2 includes those same measurements along with features derived from Combine sensor tracking.&nbsp;

The tracking allowed us to examine movement characteristics that traditional measurements cannot fully capture, including peak speed, acceleration, deceleration, and time to reach peak speed. We engineered these features from the 40-yd dash, shuttle, three-cone drill, and position drills. For position drills, we standardized measurements within each drill before leveraging them for each player. We also selected each player’s best recorded attempt.&nbsp;

Rather than use the same outcome for every position, we evaluated three position groups using different measures of regular-season performance:&nbsp;

* **Pass catchers:** Separation at the moment of the throw.  
* **Offensive linemen:** Peak pressure probability allowed on pass plays.  
* **Defensive linemen:** Time from the snap to their first movement.

We adjusted play-level outcomes for context before calculating each player’s average. For example, OL were compared within their alignment, while receivers were compared by route and alignment. This helped reduce differences caused by player roles rather than individual performance.

We used XGBoost with a relatively shallow and regularized setup to account for our small sample sizes. Each model used a maximum tree depth of 2, 200 trees, a learning rate of 0.03, and an L2 regularization value of 5\. Missing drill measurements were handled natively by XGBoost rather than being imputed.&nbsp;

To evaluate the pipelines, we used five-fold-validation repeated ten times, keeping the same player splits across both pipelines and a group-average baseline. We compared their out-of-sample R^2 values to determine whether the models improved on simply predicting the group average. We also calculated Spearman correlations between individual Combine measurements and performance outcomes, applying a correction to account for multiple comparisons.&nbsp;

Our team worked on data preparation, connecting Combine measurements to regular-season performance, feature engineering, model development, and evaluation. We used the provided Big Data Bowl datasets and developed our own outcome measures and modeling pipelines. The final notebook and code are available in our Github repository and public Kaggle notebook.

## 3\. How we tested it

We tested with a 5-fold cross-validation and repeated it 10 times. In each split the model trained on 80% of the players and was tested on the other 20%. We used the same splits for each model. We also split by player so there wasn’t a player that was in the training and test data.

Our baseline was just predicting the average in game score of the training players, for the players in the test group. If it wasn’t beating the baseline, then our model wasn’t predicting good enough.

The main score was out of sample R^2.&nbsp;

To avoid leakage we made sure each player was either in just the training or test, not both. We made sure not to tune the model after the training and before the test or else that would make our model look better than it actually was.&nbsp;

Since the NFL Big Data Bowl 2027 is a write up competition, we were not able to compare to a Kaggle score test. The entries are notebooks, and writeups that are judged by NFL team analysts. There was no specific direction for the competition either, it was to be creative and show us your results.

## 4\. Results

For our main result adding the sensor tracking data did not improve our predictions of game performance. For WR’s and TE’s both of our pipelines beat the baseline, but it was slightly. Adding the sensor features for the group raised the R^2 from .06 to .09, but pipeline 2 still only 6 of the 10 repeats, so no true improvement seen. As for the defensive lineman and offensive lineman, both models were worse than the baseline.&nbsp;

![R-squared by position group and pipeline](outputs/fig1_r2_by_group_and_pipeline.png)

Even though the full models didn’t improve, we did have some individual sensor measurements that did line up with game performance in the defensive lineman. For the DL 15 measurements passed our testing correction, and 9 of those were sensor features. The best and strongest sensor ones were from the position drills with top speed and acceleration both having a correlation of 0.37 with quicker get-off time. With traditional measurements the 40 yard dash, and broad jump both separately had a 0.39 correlation.&nbsp;

![Strongest single links to game performance](outputs/fig2_drill_translation_correlations.png)

![Best sensor measurement vs. game outcome](outputs/fig3_best_tracking_feature_scatter.png)

Our two pipelines were different in design where one had just the 12 combine results, and the second one had those plus the 21 sensor features we built from the sensor data given. Both used the same XGBoost model and same cross-validation splits.&nbsp;

At first we used a single 75/25 train/test split and the sensor data raised the error. One split was too noisy to trust, so we switched to cross-validation. We also at first were predicting career games started, this we realized mostly just tracks playing time not a real game performance. So, we decided to use some of the player\_play data to build a model that can predict actual game play. We couldn’t figure out how to implement the DB data, so we stuck with WR’s, TE’s, DL, and OL. For DL, and OL the added sensor features made their models worse, the models mostly picked up noise instead of patterns.

## 5\. What worked, what didn't, and what's uncertain

**What worked.&nbsp;**

We initially used career games started as our target response, which really just collapsed to a player’s playing time rather than their individual performance. Switching to in-game play statistics like wide receiver \+ tight end separation, offensive line pressure probability, and defensive line get-off produced predictions that were more in line for what we needed for the Kaggle competition. Additionally, adjusting for each play for players that line up in the same spot was crucial to removing the confounding effect of the characteristics of player position influencing our target variables. Our evaluation process also seemed fairly robust since we didn’t have a leaderboard or test set. Using repeated 5-fold CV with rank correlations helped identify the real significance of our results.

**What didn't work.**

Our hypothesis on sensor tracking didn’t align with the results from the data. For the first player position group, we saw a modest jump in OOS R^2 from .06 to .09, but since this failed in 6 of 10 repeats, it was practically noise. The pipelines then fared much worse than our baseline model for the defensive line and the offensive line.&nbsp;

**Why the models struggled.**

There were 33 features for each player position group, which, after eliminating two player position groups, left less than 100 players in each group. So, the number of features combined with our limited data overwhelmed the ability of our gradient boosted models to find consistent, meaningful patterns. Perhaps more importantly, a lot of the NFL combine measurements and engineered features likely have strong underlying correlation that track one trait through different tests (like the 40 yard dash and 10-yard dash measuring explosiveness). Missing data was also fairly disabling, since, in some groups, only about ⅓-½ of players had measurements for the original combine features such as shuttle and three-cone. We believe this is why the enhanced pipeline actually performed much worse than both the first pipeline and the baseline across the defensive linemen group.&nbsp;

**What remains uncertain.**

It’s still unclear whether tracking is not useful at all, or if our XGBoost pipeline would instead perform better with a simpler model, or even if the subset of the data that we selected is so limited that we aren’t able to generate conclusive results. We also don’t know how well our model would perform on these player groups from different draft years.&nbsp;

## 6\. What we learned, contributions, and sources

**What we learned.&nbsp;**

This Kaggle competition is fairly interesting because there’s no concrete test set for the abundant variety of combine data provided. It took us a fair amount of forethought to frame a theory that was 1\) practical to implement, 2\) seemed logical based on our knowledge and intuition, and 3\) used data from the Kaggle competition that we actually understood. This was one of the most important and difficult steps in the project, and it taught us how intensive the preparation for formulating a research question can be, even before we get to the actual data collection and preprocessing steps (which generally take the most amount of time for a lot of different experiments).&nbsp;

Additionally, we discovered how to apply the concepts we learned in class to model selection, feature engineering, and proper evaluation. This further allowed us to experience how our assumptions aligned with our tests, how to appropriately quantify and communicate results without being misled by trivial findings that appear significant on the surface.

**Next step.**

We don’t have any outlined next steps for this project in this class, but if we wanted to iterate further, we could swap our model out for a simpler one, as was mentioned above. Then, we could assess performance using data with the 21 engineered features and without. We also could merge some of the redundant features into a single predictor, such as “explosiveness” which blends the aspects of the 40 yard dash, 10 yard split, and vertical, etc.&nbsp;

As explained previously, we omitted the defensive backs from the player position groups we trained on. Including coverage for this group might reveal a tighter match between the sensor data and in game play performance.&nbsp;

**Team contributions.**

- **Jose De Leon: Initial set up and combing through datasets to create a question, initial pipeline creation and helping other pipeline creation, write up contribution and presentation contribution.**  
- **Nick Austin: Pipeline enhancements; model tuning; dataset preprocessing; presentation & writeup**  
- **Rylan Van Komen: Lots of EDA and creative ideas for modeling, built pipelines with Game tracking sensor data, contributed to feature engineering Gradient Boost modeling, setup and run section.**

**Sources.**

[https\://www\.kaggle.com/competitions/nfl-big-data-bowl-2027/data](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data)

[https\://kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/fast-in-drills-fast-off-the-snap](https://kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/fast-in-drills-fast-off-the-snap·)

**AI use.&nbsp;**

We employed AI to help us construct most of our steps in our pipelines. We also used it to write and revise summaries for checkpoints. Our slide deck was also AI generated before editing it manually.

**Setup and run instructions:**&nbsp;

[https\://github.com/JDeleon2342/Stat486-Kaggle-Project/blob/main/README.md](https://github.com/JDeleon2342/Stat486-Kaggle-Project/blob/main/README.md)

&nbsp;

&nbsp;