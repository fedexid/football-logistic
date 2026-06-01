# Home Advantage Analysis with Logistic Regression (2016–2026)

## 📊 Project Overview

This project quantifies **home advantage** in international football using **logistic regression**.

> "Does playing at home significantly increase a team's chances of winning? And how does this vary by tournament type?"

## Dataset

- Source: https://www.kaggle.com/datasets/martj42/international-football-results-from-1872-to-2017
- Size: 49287 Rows and 9 Columns
- Target Variable: "home*win" (home_score > away_score) \_draws are excluded*
- Features Variables: "tournament", "neutral" (whether match played in neutral venue or not)

## Tech Stack

- **Language**: Python
  - **Libraries**:
    - `pandas` & `numpy` (Dataframe and Dummy Variables)
    - `matplotlib` & `seaborn` (Visualization)
    - `scikit-learn` (Model Building & Evaluation)

## Workflow

1. **Data Preprocessing**: Check Statistics, Missing Values, and Info
2. **Exploratory Data Analysis (EDA)**: Visualization of Match Count by Venue Types
3. **Feature Engineering**: Create a binary target variable for hom win and remove draw results
4. **Create a dummy variables**: Create a dummy variables for the tournament column
5. **Features & Targets**: Initialize the features and targets
6. **Split Data Training & Test**: 80/20 Split Data Training and Test
7. **Standardize Features**: Standardize the features with scaler
8. **Train Model**: Train the Logistic Regression model with the standardized feature training data
9. **Evaluation Metrics**:
    - Classification Metrics: accuracy, precision, recall, and f1-score
    - Coefficients

## Key Results

### Classification Metrics
- Accuracy:  0.6221 (62% of Predictions are Correct)
- Precision: 0.6460 (When we predict a home win, we're right 64.6% of the time)
- Recall:    0.8952 (We correctly identify 89.5% of actual home wins)
- F1-Score:  0.7504

### Coefficients
- `neutral`: $-0.3456$
    Playing on **neutral** ground reduces home win probability by ~0.35 log-odds
- `tournament_FIFA World Cup`: $-0.014917$.
    The home team aren't likely to win the world cup based on the probability odds relatively to the baseline tournament (AFC Asian Cup) 
- `Merdeka Tournament`: $+0.190021$
    The home team more likely to win in Merdeka Tournament (relative to AFC Asian Cup)

> Compare each tournament relative to the **baseline tournament** (AFC Asian Cup). Positive = more home advantage in that tournament.


## Visualization

### Confusion Matrix
![Confusion Matrix by Test Set](image-1.png)

### Top 30 Coefficient Plot by Absolute Coefficient
![Coefficient Plot Top 30](image.png)
> Playing in Neutral Venue reduce home win probability
