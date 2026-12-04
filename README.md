# Premier League MLOps --- Final Standings & European Qualification Predictor

> **Project type:** End-to-end Machine Learning Operations (MLOps)\
> **Competition:** English Premier League (EPL)\
> **Target season:** 2026/2027\
> **Primary output:** A predicted final table containing all 20 teams,
> their predicted final points, and their predicted positions.\
> **Additional output:** Visual qualification and relegation zones, plus
> uncertainty estimates.

------------------------------------------------------------------------

## 1. Project Overview

The goal is to build an end-to-end MLOps application that predicts the
final Premier League standings for the 2026/2027 season.

The application must produce a complete table of all 20 clubs, ranked
from position 1 to position 20, with each club's predicted final points.

The system will use historical Premier League match data and the results
and fixtures of the current season. It will estimate the outcomes of
remaining matches, simulate possible completions of the season,
calculate each club's final points, and rank the clubs.

The application will also visualize European qualification places and
the relegation zone.

### Main questions the application should answer

-   Which team is predicted to finish first?
-   What are the predicted final points for every team?
-   What is the predicted position of each team?
-   Which teams are in the Champions League, Europa League and
    Conference League qualification zones under the selected allocation
    scenario?
-   Which teams are in the relegation zone?
-   How uncertain are the predicted points and positions?
-   How do predictions change after new match results arrive?

### Important distinction

The system's primary deliverable is **one complete predicted league
table**, not merely a list of individual match predictions.

Match-level predictions are an intermediate step used to estimate the
final points and standings.

------------------------------------------------------------------------

## 2. Scope and Expected Output

### 2.1 Input

The prediction pipeline requires:

1.  Historical completed Premier League matches.
2.  Current-season completed match results.
3.  Current-season league standings, calculated from completed results.
4.  Remaining fixtures for the current season.
5.  Pre-match team features calculated without future information.

### 2.2 Final table

The dashboard should display a table similar to the following. Values
below are illustrative only and are not real predictions.

  --------------------------------------------------------------------------
      Position Team           Current    Predicted    Predicted Zone
                               points final points       points 
                                                      remaining 
  ------------ --------- ------------ ------------ ------------ ------------
             1 Team A              30           86           56 Champions
                                                                League

             2 Team B              28           82           54 Champions
                                                                League

             3 Team C              27           78           51 Champions
                                                                League

             4 Team D              25           74           49 Champions
                                                                League

             5 Team E              24           70           46 Europa
                                                                League

             6 Team F              23           67           44 Conference
                                                                League\*

           ... ...                ...          ...          ... ...

            18 Team R              12           34           22 Relegation

            19 Team S              10           30           20 Relegation

            20 Team T               8           25           17 Relegation
  --------------------------------------------------------------------------

\*European qualification is conditional on the official allocation for
the relevant season and the winners of domestic cup competitions.

The actual output must contain all 20 clubs from the target season.
Never hardcode illustrative teams or values.

### 2.3 Output fields

At minimum:

-   `position`
-   `team`
-   `played`
-   `current_points`
-   `predicted_final_points`
-   `predicted_points_remaining`
-   `predicted_position`
-   `qualification_zone`
-   `expected_position`
-   `position_probability` or a position-probability summary
-   `points_lower_bound`
-   `points_upper_bound`

The uncertainty fields can be based on simulation percentiles, for
example the 10th and 90th percentiles.

------------------------------------------------------------------------

## 3. European Qualification and Relegation Visualization

A key dashboard feature is to color-code the predicted table according
to qualification and relegation zones.

### 3.1 Proposed visual legend

  Color     Zone                     Default illustrative allocation
  --------- ------------------------ ---------------------------------
  Blue      UEFA Champions League    Positions 1--4
  Orange    UEFA Europa League       Position 5
  Green     UEFA Conference League   Position 6
  Red       Relegation               Positions 18--20
  Neutral   Other positions          Remaining positions

These are **default illustrative rules**, not guaranteed allocations for
2026/2027.

### 3.2 Important allocation rules

European qualification is not always a simple fixed mapping of league
positions:

-   The number of Champions League places can change due to UEFA's
    European Performance Spots.
-   Domestic cup winners can receive Europa League places.
-   If a cup winner has already qualified for Europe through the league,
    the allocation can be reassigned according to the applicable
    competition regulations.
-   Conference League access can depend on domestic cup outcomes and
    reassignment rules.
-   The applicable UEFA and FA/Premier League rules must be checked for
    the target season.

Therefore, implement qualification rules as configuration rather than
hardcoding them into the ML model.

Example configuration:

``` yaml
season: "2026/2027"

qualification:
  champions_league:
    positions: [1, 2, 3, 4]
  europa_league:
    positions: [5]
  conference_league:
    positions: [6]

relegation:
  positions: [18, 19, 20]

allocation_mode: "illustrative_default"
```

The configuration above is a starting scenario only. Update it when
official 2026/2027 allocation rules and cup outcomes are verified.

The dashboard should show the selected allocation scenario and indicate
when it is provisional.

### 3.3 Dashboard table design

The predicted table should include:

-   Colored position/row indicators.
-   A legend explaining every zone.
-   A clear label distinguishing predicted positions from actual current
    positions.
-   Current points and predicted final points.
-   Optional uncertainty ranges.
-   A note that European places are conditional on official allocation
    and cup results.

Do not use the color zone as a model feature. It is a visualization and
rule-based interpretation of the predicted position.

------------------------------------------------------------------------

## 4. Data Sources

### 4.1 Primary source: Football-Data.co.uk

Website: https://www.football-data.co.uk/englandm.php

This is the recommended starting point for historical match data. It
provides downloadable CSV files for English football competitions and
includes historical match results and, depending on season, additional
statistics.

Useful columns may include:

  Column       Meaning
  ------------ --------------------------------------
  `Date`       Match date
  `HomeTeam`   Home club
  `AwayTeam`   Away club
  `FTHG`       Full-time home goals
  `FTAG`       Full-time away goals
  `FTR`        Full-time result: H, D or A
  `HS`         Home shots, when available
  `AS`         Away shots, when available
  `HST`        Home shots on target, when available
  `AST`        Away shots on target, when available
  `HC`         Home corners, when available
  `AC`         Away corners, when available
  `HY`         Home yellow cards, when available
  `AY`         Away yellow cards, when available

The availability of statistics differs by season. Do not assume every
column exists in every historical file.

### 4.2 Other possible sources

-   Kaggle: https://www.kaggle.com/datasets
-   Premier League official website: https://www.premierleague.com/
-   DataHub football datasets:
    https://datahub.io/football/english-premier-league

Use sources whose licensing and terms permit the intended academic use.
Record the source, download date, season and file version.

### 4.3 Recommended initial data range

Start with approximately ten historical seasons, then expand if the data
quality and feature consistency are satisfactory.

Suggested split for an initial chronological experiment:

-   Training: 2015/16--2021/22
-   Validation: 2022/23--2023/24
-   Test: 2024/25--2025/26
-   Current prediction: 2026/27

This is a starting split, not a permanent rule. Use rolling-origin
backtesting and ensure every feature is calculated using information
available before the match being predicted.

### 4.4 Data collection requirements

The ingestion process should:

1.  Download or retrieve the season files.
2.  Store original files in `data/raw/`.
3.  Record source URL and retrieval date.
4.  Standardize column names and team names.
5.  Parse dates consistently.
6.  Handle missing values explicitly.
7.  Remove or flag duplicate fixtures.
8.  Validate completed match scores and result labels.
9.  Separate completed matches from scheduled fixtures.
10. Preserve the original source data unchanged.

Do not silently replace missing statistics with zero. Zero can mean a
genuine match statistic, while missing means unavailable.

------------------------------------------------------------------------

## 5. Problem Formulation and ML Strategy

### 5.1 Recommended approach: match outcome probabilities + season simulation

The project should use a match-level classification model to estimate:

-   Home win probability: `P(H)`
-   Draw probability: `P(D)`
-   Away win probability: `P(A)`

The three probabilities should sum to 1.

For every remaining fixture, the model predicts these probabilities. A
season simulator then generates possible match outcomes and calculates
the resulting final points for every club.

The final table is produced by aggregating the simulations.

This is recommended over directly training a regression model on only 20
team observations per season.

### 5.2 Match-level target

Use the full-time result:

``` python
target = FTR

H = home win
D = draw
A = away win
```

A model prediction might look like:

``` python
{
    "home_win": 0.50,
    "draw": 0.25,
    "away_win": 0.25
}
```

These values are illustrative.

### 5.3 Expected points for one fixture

The points awarded in the Premier League are:

-   Win: 3 points.
-   Draw: 1 point.
-   Loss: 0 points.

For the home team:

``` text
expected_home_points = 3 * P(H) + 1 * P(D)
```

For the away team:

``` text
expected_away_points = 3 * P(A) + 1 * P(D)
```

For example, if the probabilities are 0.50, 0.25 and 0.25:

``` text
Home expected points = 3 * 0.50 + 1 * 0.25 = 1.75
Away expected points = 3 * 0.25 + 1 * 0.25 = 1.00
```

These are expected values, not actual match points.

### 5.4 Monte Carlo season simulation

Use Monte Carlo simulation to represent uncertainty in the remaining
fixtures.

Recommended initial setting: 10,000 simulations, configurable for
experimentation.

For each simulation:

1.  Start with the current points, wins, draws, losses, goals for and
    goals against.
2.  Iterate over every remaining fixture.
3.  Obtain the predicted outcome probabilities.
4.  Sample one outcome according to those probabilities.
5.  Award points and update the simulated statistics.
6.  After all remaining fixtures, calculate each team's final points and
    position.
7.  Store the resulting table.

After all simulations, calculate for each team:

-   Mean final points.
-   Median final points.
-   10th percentile final points.
-   90th percentile final points.
-   Mean or median final position.
-   Probability of finishing in each position.
-   Probability of finishing in each configured qualification zone.
-   Probability of relegation.

### 5.5 Final predicted table

The main table should be sorted by mean predicted final points,
descending.

For a more realistic official-style ranking, points ties must be handled
carefully. The Premier League uses goal difference and then goals scored
as important tie-breakers. The simulation should therefore track goals
and use a coherent score-generation method if it is expected to estimate
those tie-breakers.

A simple three-class outcome model does not predict exact goals. Options
include:

-   Add a separate goals model, such as Poisson models for home and away
    goals.
-   Use a model that predicts scorelines or goal distributions.
-   If only outcome probabilities are available, clearly label points
    ties as unresolved or use a documented approximate tie-breaker for
    display.

Do not pretend that an arbitrary alphabetical tie-breaker is an official
league ranking.

------------------------------------------------------------------------

## 6. Feature Engineering

Every feature must be computed using data available before the fixture
date.

Suggested features:

  -----------------------------------------------------------------------
  Feature                             Description
  ----------------------------------- -----------------------------------
  `home_form_5`                       Home team's points over its last
                                      five completed matches

  `away_form_5`                       Away team's points over its last
                                      five completed matches

  `home_form_10`                      Home team's points over its last
                                      ten completed matches

  `away_form_10`                      Away team's points over its last
                                      ten completed matches

  `home_goals_avg_5`                  Home team's average goals scored in
                                      its last five matches

  `away_goals_avg_5`                  Away team's average goals scored in
                                      its last five matches

  `home_conceded_avg_5`               Home team's average goals conceded
                                      in its last five matches

  `away_conceded_avg_5`               Away team's average goals conceded
                                      in its last five matches

  `home_win_rate`                     Home team's recent win rate

  `away_win_rate`                     Away team's recent win rate

  `home_elo`                          Home team's pre-match Elo rating

  `away_elo`                          Away team's pre-match Elo rating

  `elo_difference`                    Home Elo minus away Elo

  `home_rest_days`                    Days since home team's previous
                                      match

  `away_rest_days`                    Days since away team's previous
                                      match

  `home_advantage`                    Indicator that the first team is
                                      playing at home
  -----------------------------------------------------------------------

Potential later features:

-   Rolling shots and shots-on-target statistics.
-   Rolling corners.
-   Rolling cards.
-   Season-to-date home and away performance.
-   Promoted-team indicator.
-   Strength of recent opponents.

Use only features that are reliably available for both historical and
current matches. Avoid future information and post-match statistics for
a pre-match prediction.

### Data leakage prevention

For a match played on date `t`, rolling features must only use matches
before `t`.

Use chronological sorting and operations such as a shifted rolling
window. Test this explicitly.

Do not:

-   Use the match's final score as an input.
-   Use final-season statistics when predicting an earlier match.
-   Randomly split matches across time if that allows future information
    into training.
-   Calculate rolling averages before shifting past the current match.

------------------------------------------------------------------------

## 7. Models and Evaluation

### 7.1 Candidate models

  Model                             Purpose
  --------------------------------- -----------------------------------------
  Multinomial Logistic Regression   Simple baseline
  Random Forest Classifier          Nonlinear baseline
  XGBoost Classifier                Main candidate
  LightGBM Classifier               Efficient gradient boosting alternative

Start with a simple baseline before tuning complex models.

### 7.2 Probability calibration

Because the simulator uses predicted probabilities, probability quality
matters.

Evaluate calibration and consider:

-   Sigmoid calibration.
-   Isotonic calibration.

Fit calibration using validation data only, without contaminating the
final test set.

### 7.3 Match-level metrics

-   Accuracy.
-   Macro F1-score.
-   Log Loss.
-   Multiclass Brier Score.
-   Calibration plots.

Do not choose a model based on accuracy alone. A model with
better-calibrated probabilities can produce better season simulations
even if its accuracy is similar.

### 7.4 Final-table metrics

Backtest the complete season prediction process on historical seasons.

Compare predicted and actual final tables using:

-   MAE of final team points.
-   RMSE of final team points.
-   Spearman rank correlation.
-   Mean absolute position error.
-   Top-four overlap.
-   Relegation-zone overlap.

The test must simulate what would have been known at the chosen
prediction date in each historical season.

### 7.5 Baselines

Compare the model against simple alternatives:

-   Current-points-only baseline.
-   Current points plus remaining fixtures at a fixed points-per-match
    rate.
-   Historical team-strength baseline.
-   Elo-based outcome probabilities.

This shows whether the ML system adds value over simple approaches.

------------------------------------------------------------------------

## 8. MLOps Architecture

The project should have a reproducible pipeline from raw data to
deployed predictions.

### 8.1 Technology stack

  -----------------------------------------------------------------------
  Layer                   Technology              Responsibility
  ----------------------- ----------------------- -----------------------
  Language                Python                  Main development
                                                  language

  Data processing         Pandas, NumPy           Data manipulation

  Validation              Pandera                 Data schema and quality
                                                  checks

  ML                      Scikit-learn, XGBoost,  Model training
                          LightGBM                

  Data versioning         DVC                     Dataset and pipeline
                                                  versioning

  Code versioning         Git, GitHub             Source control

  Experiment tracking     MLflow                  Parameters, metrics and
                                                  artifacts

  Model registry          MLflow Model Registry   Model versions and
                                                  lifecycle

  API                     FastAPI                 Prediction service

  Dashboard               Streamlit               Interactive
                                                  visualization

  Containerization        Docker                  Reproducible services

  Multi-service runtime   Docker Compose          Local orchestration

  CI/CD                   GitHub Actions          Automated checks and
                                                  workflows

  Monitoring              Evidently               Data and prediction
                                                  drift reports

  Testing                 Pytest                  Automated tests
  -----------------------------------------------------------------------

### 8.2 Responsibilities

**Git and GitHub** - Track code changes. - Manage branches and pull
requests. - Store documentation and workflows.

**DVC** - Version raw and processed data where appropriate. - Track
pipeline dependencies and artifacts. - Reproduce data and model
preparation stages.

**MLflow** - Track model parameters and metrics. - Store model
artifacts. - Compare experiments. - Register and version candidate
models.

**GitHub Actions** - Run linting and tests. - Validate code changes. -
Run selected pipeline checks. - Trigger controlled retraining workflows.

**Docker and Docker Compose** - Package the API, dashboard and
supporting services. - Run the application consistently across
environments.

**Evidently** - Monitor changes in feature distributions. - Monitor
prediction distributions. - Evaluate model quality after actual match
results become available.

### 8.3 Monitoring with delayed ground truth

Football predictions have delayed labels: a match prediction cannot be
evaluated until the match has finished.

Separate monitoring into:

1.  **Immediate monitoring:** missing data, schema changes, invalid team
    names, feature drift and prediction drift.
2.  **Delayed monitoring:** match outcome metrics, calibration, points
    error and ranking error after actual results arrive.

A drift alert should not automatically mean that a model must be
retrained. Use validation and a controlled model promotion process.

------------------------------------------------------------------------

## 9. System Architecture

``` text
                  DATA SOURCES
                       |
                       v
               DATA INGESTION
                       |
                       v
              DATA VALIDATION
                       |
                       v
              PREPROCESSING
                       |
                       v
             FEATURE ENGINEERING
                       |
                       v
              DVC DATA PIPELINE
                       |
                       v
                MODEL TRAINING
                       |
                       v
              MODEL EVALUATION
                       |
                 MLflow Registry
                       |
                       v
             MATCH PROBABILITY MODEL
                       |
                       v
              REMAINING FIXTURES
                       |
                       v
              MONTE CARLO ENGINE
                       |
                       v
              FINAL POINTS TABLE
                       |
                       v
                 FASTAPI
                       |
                       v
                STREAMLIT UI
                       |
                       v
          PREDICTED PREMIER LEAGUE TABLE

Supporting infrastructure:
GitHub Actions | Docker | MLflow | DVC | Evidently | Pytest
```

------------------------------------------------------------------------

## 10. Recommended Project Structure

``` text
premier-league-mlops/
│
├── data/
│   ├── raw/
│   │   ├── historical/
│   │   └── current/
│   └── processed/
│
├── notebooks/
│   └── 01_exploratory_analysis.ipynb
│
├── src/
│   ├── ingestion/
│   │   └── download_data.py
│   │
│   ├── preprocessing/
│   │   ├── clean_data.py
│   │   └── validate_data.py
│   │
│   ├── features/
│   │   └── build_features.py
│   │
│   ├── models/
│   │   ├── train.py
│   │   ├── evaluate.py
│   │   ├── calibrate.py
│   │   └── predict.py
│   │
│   └── simulation/
│       ├── monte_carlo.py
│       └── standings.py
│
├── api/
│   ├── main.py
│   └── schemas.py
│
├── dashboard/
│   ├── app.py
│   └── pages/
│       ├── standings.py
│       ├── team_analysis.py
│       ├── simulation.py
│       └── monitoring.py
│
├── monitoring/
│   └── monitor.py
│
├── tests/
│   ├── test_ingestion.py
│   ├── test_data.py
│   ├── test_features.py
│   ├── test_model.py
│   ├── test_simulation.py
│   └── test_api.py
│
├── configs/
│   ├── config.yaml
│   └── qualification.yaml
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── retraining.yml
│
├── dvc.yaml
├── params.yaml
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .gitignore
└── README.md
```

Do not commit large raw datasets or model artifacts directly to Git
unless there is a specific reason. Use DVC-compatible storage or another
appropriate artifact store.

------------------------------------------------------------------------

## 11. DVC Pipeline

The DVC pipeline should be divided into reproducible stages.

``` text
download_data
      |
      v
validate_data
      |
      v
preprocess_data
      |
      v
build_features
      |
      v
train_model
      |
      v
evaluate_model
      |
      v
calibrate_model
      |
      v
generate_match_probabilities
      |
      v
simulate_season
      |
      v
generate_final_standings
```

The exact stage dependencies and outputs should be declared in
`dvc.yaml`.

Example commands:

``` bash
dvc init
dvc add data/raw
dvc repro
dvc dag
```

Configure remote storage before relying on DVC for collaboration or
backups.

------------------------------------------------------------------------

## 12. API Design

FastAPI should expose endpoints such as:

  Method   Endpoint                Purpose
  -------- ----------------------- ------------------------------------
  GET      `/health`               Service health
  GET      `/standings/current`    Actual current standings
  GET      `/fixtures/remaining`   Remaining fixtures
  POST     `/predict/standings`    Generate predicted final standings
  GET      `/predict/latest`       Retrieve latest prediction
  GET      `/models/current`       Active model information
  GET      `/monitoring/report`    Latest monitoring summary

Example request:

``` json
{
  "season": "2026/2027",
  "simulations": 10000
}
```

Example response shape:

``` json
{
  "season": "2026/2027",
  "model_version": "1",
  "simulation_count": 10000,
  "standings": [
    {
      "position": 1,
      "team": "Example FC",
      "current_points": 30,
      "predicted_final_points": 82.4,
      "points_p10": 74,
      "points_p90": 91,
      "qualification_zone": "champions_league"
    }
  ]
}
```

All names and values in this example are placeholders.

------------------------------------------------------------------------

## 13. Dashboard Requirements

Build the dashboard with Streamlit.

### Page 1 --- Predicted Standings

Main page showing:

-   Complete table of 20 teams.
-   Predicted position.
-   Team name and optional crest.
-   Current points.
-   Predicted final points.
-   Predicted points remaining.
-   Uncertainty interval.
-   Qualification/relegation zone.

Include a color legend:

-   Blue: Champions League zone.
-   Orange: Europa League zone.
-   Green: Conference League zone.
-   Red: Relegation zone.
-   Neutral: Other positions.

The qualification allocation should be configurable and visibly marked
as provisional when it has not been officially confirmed.

### Page 2 --- Team Analysis

For a selected team:

-   Current points and matches played.
-   Recent form.
-   Goals scored and conceded.
-   Remaining fixtures.
-   Expected points from remaining matches.
-   Predicted final points.
-   Predicted position distribution.

### Page 3 --- Season Simulation

Show:

-   Simulation count.
-   Distribution of final points.
-   Expected and median final points.
-   Probability of each final position.
-   Probability of European qualification.
-   Probability of relegation.

### Page 4 --- MLOps Monitoring

Show:

-   Active model version.
-   Last training date.
-   Dataset version.
-   Validation metrics.
-   Data drift report.
-   Prediction drift report.
-   Delayed model-performance metrics.

------------------------------------------------------------------------

## 14. CI/CD and Automation

### CI workflow

On pull requests and pushes:

1.  Install dependencies.
2.  Run formatting/lint checks.
3.  Run unit tests.
4.  Validate data schemas using test fixtures.
5.  Test feature engineering.
6.  Test simulation logic.
7.  Test API endpoints.
8.  Build the Docker image.

Do not require a live download from an external data provider for every
unit test. Use small, controlled test fixtures.

### Retraining workflow

A controlled workflow can be triggered when:

-   New completed match results are available.
-   A scheduled update runs.
-   A maintainer manually requests retraining.

Suggested process:

1.  Ingest updated data.
2.  Validate new records.
3.  Update processed features.
4.  Run the training pipeline.
5.  Compare the candidate with the active model.
6.  Evaluate calibration and backtesting metrics.
7.  Register the candidate.
8.  Promote it only if it passes defined acceptance criteria.
9.  Generate a new prediction.
10. Store prediction metadata and dataset/model versions.

Do not automatically promote every newly trained model.

------------------------------------------------------------------------

## 15. Testing Strategy

Test the correctness of the football rules as well as the software.

### Data tests

-   No duplicate completed fixtures.
-   Valid dates.
-   Valid team identifiers.
-   Valid result labels.
-   Scores are nonnegative.
-   Completed matches have valid scores.
-   Scheduled matches do not have final scores.

### Feature tests

-   Rolling features do not use future matches.
-   Features are reproducible.
-   Home and away statistics are assigned correctly.
-   Missing historical data is handled consistently.

### Simulation tests

-   Exactly 20 current-season clubs are represented.
-   Every remaining fixture is processed once per simulation.
-   A win awards 3 points to the winner and 0 to the loser.
-   A draw awards 1 point to each club.
-   Every completed match is already reflected in current points and is
    not simulated again.
-   No team receives points for an unplayed fixture without a simulated
    result.
-   Every simulated table contains all 20 clubs.
-   Total league points are consistent with the simulated match
    outcomes.

### API tests

-   Valid prediction requests return the expected schema.
-   Invalid simulation counts are rejected.
-   Missing or unknown teams are handled.
-   Model loading errors are reported clearly.

------------------------------------------------------------------------

## 16. Six-Week Implementation Roadmap

### Week 1 --- Data Engineering

Tasks:

-   Create the GitHub repository.
-   Download historical EPL CSV files.
-   Download current-season results and fixtures.
-   Combine historical data.
-   Standardize team names.
-   Validate data quality.
-   Separate completed matches from remaining fixtures.

**Deliverable:** Clean, versionable match dataset.

### Week 2 --- EDA and Feature Engineering

Tasks:

-   Analyze team and match statistics.
-   Explore home and away performance.
-   Calculate rolling form features.
-   Create Elo ratings.
-   Build chronological training data.
-   Verify leakage prevention.

**Deliverable:** ML-ready dataset and EDA notebook.

### Week 3 --- Machine Learning

Tasks:

-   Train baseline Logistic Regression.
-   Train Random Forest.
-   Train XGBoost and/or LightGBM.
-   Perform chronological validation.
-   Compare metrics.
-   Calibrate probabilities.
-   Run historical season backtests.

**Deliverable:** Selected, evaluated match-probability model.

### Week 4 --- MLOps Integration

Tasks:

-   Initialize DVC.
-   Build the reproducible pipeline.
-   Integrate MLflow tracking.
-   Compare experiments.
-   Register model versions.
-   Store configuration and artifacts.

**Deliverable:** Reproducible and tracked ML pipeline.

### Week 5 --- Prediction Engine and Deployment

Tasks:

-   Build Monte Carlo season simulation.
-   Calculate predicted final points.
-   Generate the complete ranked table.
-   Build FastAPI.
-   Build Streamlit pages.
-   Add qualification-zone visualization.
-   Containerize services.

**Deliverable:** Working prediction application.

### Week 6 --- Automation and Monitoring

Tasks:

-   Implement GitHub Actions.
-   Add automated tests.
-   Configure data updates.
-   Add monitoring reports.
-   Implement controlled retraining.
-   Document setup and architecture.
-   Prepare the final demonstration.

**Deliverable:** Complete end-to-end MLOps project.

------------------------------------------------------------------------

## 17. Final Demonstration Scenario

The final project demonstration should show the complete lifecycle:

1.  Load historical data and current-season results.
2.  Show the data validation report.
3.  Open MLflow and compare trained models.
4.  Show the selected model and its version.
5.  Request a new season prediction.
6.  Run the Monte Carlo simulation.
7.  Display all 20 clubs in the predicted table.
8.  Explain the colored European qualification and relegation zones.
9.  Open team analysis and simulation uncertainty.
10. Show Docker services running.
11. Show GitHub Actions tests passing.
12. Show a monitoring report.
13. Update match data and demonstrate how the prediction pipeline can be
    rerun.

The project should clearly distinguish actual current standings from
predicted final standings.

------------------------------------------------------------------------

## 18. Success Criteria

The project is complete when:

-   [ ] Historical data ingestion works.
-   [ ] Current-season results and fixtures can be updated.
-   [ ] Data validation is automated.
-   [ ] Features are calculated without future leakage.
-   [ ] Multiple models are trained and compared.
-   [ ] Chronological backtesting is implemented.
-   [ ] Probability calibration is evaluated.
-   [ ] MLflow tracks experiments and model versions.
-   [ ] DVC reproduces the data/model pipeline.
-   [ ] Monte Carlo simulation processes every remaining fixture.
-   [ ] The final output contains all 20 clubs.
-   [ ] Every club has predicted final points and a predicted position.
-   [ ] European and relegation zones are visualized.
-   [ ] Qualification allocations are configurable and clearly
    identified.
-   [ ] FastAPI serves predictions.
-   [ ] Streamlit displays the results.
-   [ ] Docker Compose runs the application.
-   [ ] GitHub Actions executes tests.
-   [ ] Monitoring distinguishes immediate drift from delayed model
    performance.
-   [ ] Documentation explains how to reproduce the project.

------------------------------------------------------------------------

## 19. Recommended Development Order

Do not begin by building every MLOps component at once.

Follow this order:

1.  **Data first:** Download and understand the historical and
    current-season CSV files.
2.  **Correct football logic:** Calculate actual current standings and
    remaining fixtures.
3.  **ML baseline:** Train a simple match-outcome model.
4.  **Feature engineering:** Add rolling form, Elo and other pre-match
    features.
5.  **Evaluation:** Backtest complete historical seasons.
6.  **Simulation:** Generate final points and rankings for all 20 clubs.
7.  **MLOps:** Integrate DVC and MLflow.
8.  **Deployment:** Build FastAPI, Streamlit and Docker.
9.  **Automation:** Add GitHub Actions and monitoring.

### First milestone

The first milestone is deliberately small:

-   Create the repository.
-   Download several historical Premier League CSV files.
-   Download the current-season file.
-   Inspect the columns.
-   Build one clean match-level dataset.
-   Calculate the current 20-team table from completed matches.
-   Identify the remaining fixtures.

Only after this works should model training begin.

------------------------------------------------------------------------

## 20. Project Title

**Premier League 2026/2027: An End-to-End MLOps System for Predicting
Final League Standings Using Machine Learning and Monte Carlo
Simulation**

### Short description

An end-to-end MLOps platform that uses historical and current Premier
League match data to estimate match outcome probabilities, simulate the
remaining fixtures, and predict the final points and positions of all 20
clubs. The platform integrates data versioning, experiment tracking,
model deployment, automated testing, monitoring and an interactive
dashboard with configurable European qualification and relegation zones.

------------------------------------------------------------------------

## References

-   Football-Data.co.uk: https://www.football-data.co.uk/englandm.php
-   Kaggle datasets: https://www.kaggle.com/datasets
-   Premier League: https://www.premierleague.com/
-   DVC documentation: https://dvc.org/doc
-   MLflow documentation: https://mlflow.org/docs/latest/
-   Scikit-learn documentation: https://scikit-learn.org/stable/
-   XGBoost documentation: https://xgboost.readthedocs.io/
-   LightGBM documentation: https://lightgbm.readthedocs.io/
-   FastAPI documentation: https://fastapi.tiangolo.com/
-   Streamlit documentation: https://docs.streamlit.io/
-   Docker documentation: https://docs.docker.com/
-   GitHub Actions documentation: https://docs.github.com/actions
-   Evidently documentation: https://docs.evidentlyai.com/
