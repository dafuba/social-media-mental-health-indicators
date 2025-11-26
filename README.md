📖 Project Overview

This project explores the relationship between social media usage patterns and mental health indicators.
Using a synthetic dataset of 5,000 entries, we build a machine-learning model to predict an individual's mental_state based on behavioral and activity-related features derived from social media usage.

This project demonstrates:

Data preprocessing

Encoding categorical variables

Handling potential data leakage

Training a Random Forest model

Evaluating performance

Identifying feature importance

📁 Dataset Description

The dataset contains 15 columns representing user demographics, digital habits, psychological indicators, and the target label (mental_state).

Original Columns
Column Name	Description
person_name	Identifier (dropped)
age	Age of the individual
date	Entry timestamp (dropped)
gender	Gender (categorical)
platform	Most used social media platform
daily_screen_time_min	Total daily device usage
social_media_time_min	Daily time spent on social media
negative_interactions_count	Number of negative online interactions
positive_interactions_count	Number of positive online interactions
sleep_hours	Daily sleep duration
physical_activity_min	Daily physical activity duration
anxiety_level	Self-rated anxiety (0–10)
stress_level	Self-rated stress (0–10)
mood_level	Mood rating (0–10)
mental_state	Target variable — mental health category
🧹 Preprocessing Steps
1. Dropped Unnecessary Columns

person_name

date

These do not contribute predictive value.

2. One-Hot Encoded Categorical Features

Applied to:

gender

platform

Using:

pd.get_dummies(..., drop_first=True)

3. Target Encoding

mental_state was label-encoded into numeric classes.

4. Train-Test Split

Data split into:

80% training

20% testing
Using stratify=y to preserve class balance.

⚠️ Data Leakage Notice

During correlation analysis, the following features showed very high correlation with the target:

anxiety_level

stress_level

mood_level

These variables effectively define the mental_state, meaning the dataset is synthetic and includes leakage.
To build a fair model, these columns were removed before training.

🤖 Modeling

A RandomForestClassifier was selected for its stability and robustness without feature scaling.

Training Setup
rf_clf = RandomForestClassifier(
    n_estimators=200,
    random_state=42,
    n_jobs=-1
)

Evaluation Metrics

Accuracy

Classification Report

Confusion Matrix

Feature Importance (bar plot)

After removing leaking features, the model achieved a more realistic accuracy rather than an artificial 1.000 score.

📊 Feature Importance

The strongest non-leaking predictors included:

daily_screen_time_min

social_media_time_min

negative_interactions_count

positive_interactions_count

sleep_hours

physical_activity_min

These reflect meaningful digital-behavior patterns.

⚡ Project Limitations

The dataset is synthetic and does not represent real psychological or behavioral data.

No missing values or noise — unrealistic in practical mental health analytics.

Strongly engineered correlations make learning artificially easy.

This project is ideal for machine learning practice, but not for scientific conclusions.

🎯 Future Improvements

Replace with a real mental health dataset (e.g., Reddit, survey data, DAIC-WOZ).

Add more advanced models (XGBoost, Gradient Boosting).

Experiment with explainability methods (SHAP, LIME).

Deploy the model via a simple Streamlit app.