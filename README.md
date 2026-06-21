# Social Media User Behavior Analysis

A data analytics project exploring **user behaviour on social media platforms** to understand engagement and identify the factors that drive it. The work covers data cleaning, exploratory data analysis, outlier handling, and machine learning classification on a large user-behaviour dataset.

> MSc Data Analytics — Fundamentals of Data Analytics module.

## Overview

The project analyses a large dataset of social media users (~300,000 records) spanning many behavioural and demographic attributes — daily time per platform, content preferences, income, entertainment spending, sleep, well-being scores, and more — to study what shapes user engagement.

**Workflow**
- **Preprocessing:** handling missing values, encoding categorical variables, and feature scaling.
- **Outlier detection & treatment** on numerical attributes.
- **Exploratory data analysis** with visualizations of platform usage and user distribution.
- **Machine learning:** Random Forest and K-Nearest Neighbors classifiers, evaluated with accuracy, precision, recall, and F1-score.
- **Feature importance** analysis to rank the attributes most associated with the target.

## Selected Visualizations

**Average daily time spent per platform** — usage is remarkably even across platforms:

![Average time by platform](images/avg_time_by_platform.png)

**User distribution by country** — a well-balanced dataset across six countries:

![Location distribution](images/location_distribution.png)

**Feature importance (Random Forest)** — continuous behavioural features (internet speed, entertainment spend, income, screen/usage times) carried the most weight:

![Feature importance](images/feature_importance.png)

## Model Results

| Model | Accuracy | Precision | Recall | F1-score |
|-------|:--------:|:---------:|:------:|:--------:|
| Random Forest | 0.50 | 0.50 | 0.45 | 0.48 |
| KNN | 0.50 | 0.50 | 0.50 | 0.50 |

The classifiers landed close to chance level, which is itself an informative result: in this dataset the behavioural attributes are evenly distributed and only weakly separable for the chosen target, so the analysis emphasises the EDA, feature-importance insights, and methodology rather than predictive accuracy alone.

## Tech Stack

| Area | Tools |
|------|-------|
| Language | Python |
| Data | pandas, NumPy |
| Modelling | scikit-learn (Random Forest, KNN) |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |

## Repository Structure

```
Fundamental-Data-Analytics/
├── README.md
├── notebooks/
│   └── social_media_user_behavior.ipynb
├── images/                  # EDA & model figures (shown above)
└── report/
    ├── Answer-Fundamental.pdf
    └── Assignment-brief.pdf
```

## How to Run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn requests jupyter
jupyter notebook
```

Open the notebook and run the cells in order. Update the dataset source/path in the first cells to point to your own copy of the data.

## Notes

This project was produced as an academic assignment and is shared here as part of my data analytics portfolio.
