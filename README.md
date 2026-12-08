# Pre-Departure Flight Arrival Disruption Severity Prediction

A multiclass machine learning project that predicts flight arrival disruption severity using only information available before departure.

## Project Overview

- **Objective:** Predict arrival disruption severity before flight departure
- **Task:** Four-class classification
- **Dataset:** US domestic flight records from January, February and December 2025
- **Cleaned dataset:** 1,590,669 flights
- **Modelling sample:** 120,000 stratified records
- **Final model:** Random Forest
- **Primary evaluation metric:** Macro F1

## My Contribution

I was responsible for the complete development of Model 1:

- Constructed and validated the four-class target variable
- Prevented data leakage by excluding post-departure information
- Engineered schedule, holiday, airline and geographic features
- Compared nine feature-set configurations
- Trained and tuned six classifier variations
- Evaluated models using Macro F1, AUC, class-level recall and confusion matrices
- Interpreted operational patterns and model limitations

## Target Definition

| Class | Severity | Arrival delay |
|---:|---|---|
| 0 | On-time or minor | Below 15 minutes |
| 1 | Moderate | 15–29 minutes |
| 2 | Major | 30–89 minutes |
| 3 | Severe | 90 minutes or more |

## Modelling Process

- Created a stratified sample of **120,000 flights**
- Split the sample into **70% training, 15% validation and 15% testing**
- Selected a final set of **17 pre-departure features**
- Transformed the features into **129 encoded variables**
- Applied class weighting to address class imbalance
- Used training-only cross-validation for feature and hyperparameter selection
- Evaluated final models on an unseen test set

Models evaluated:

- SGD Logistic Classifier
- Linear SVM
- Decision Tree
- Random Forest
- Soft Voting
- Weighted Soft Voting

# Results and Visual Analysis

## 1. Operational Risk Overview

![Model 1 Operational Risk Overview](figures/01_operational_risk_overview.png)

- **77.72%** of flights were on-time or delayed by less than 15 minutes.
- December recorded the highest 15+ minute disruption rate at **26.77%**.
- Sunday had the highest weekday disruption rate at **27.19%**.
- Flights scheduled between **15:00 and 22:59** showed consistently higher disruption rates.
- These patterns describe the analysed sample and should not be interpreted as causal relationships.

## 2. Model Performance Comparison

![Model Performance Comparison](figures/02_model_performance_comparison.png)

- Soft Voting achieved the highest accuracy but strongly favoured the majority class.
- Random Forest achieved the highest **Macro F1** and **Combined Score**.
- Random Forest provided the strongest balance between overall accuracy and minority-class detection.
- Accuracy alone was insufficient because the target classes were highly imbalanced.

## 3. ROC–AUC Comparison

![Unseen Test ROC Curves](figures/03_unseen_test_roc_curves.png)

- Random Forest achieved a **Macro AUC of 0.6779**.
- Its Severe Delay AUC was approximately **0.748**, the strongest class-level result.
- Moderate delays were the most difficult class to distinguish.
- Ensemble models generally produced better class separation than the linear classifiers.

## 4. Random Forest Confusion Matrix

![Random Forest Confusion Matrix](figures/04_random_forest_confusion_matrix.png)

- Random Forest correctly classified **12,304** on-time or minor-delay flights.
- It correctly identified **380 Major** and **212 Severe** delay cases.
- Severe Delay recall was approximately **24%**.
- **460 of 895** Severe Delay flights were incorrectly predicted as on-time or minor.
- The result shows improved minority-class detection, but also highlights the need for further model improvement.

## 5. Feature Importance

![Random Forest Feature Importance](figures/05_random_forest_feature_importance.png)

- Destination and origin states were the most influential feature groups.
- Scheduled elapsed time and flight distance were also important predictors.
- Airline, scheduled arrival hour and scheduled departure hour contributed additional information.
- Importance values indicate predictive contribution, not causal influence.

## Final Model Performance

| Metric | Random Forest |
|---|---:|
| Accuracy | 0.7207 |
| Macro Precision | 0.3578 |
| Macro Recall | 0.3475 |
| Macro F1 | 0.3482 |
| Combined Score | 0.4696 |
| Macro AUC | 0.6779 |
| Severe Delay Recall | 0.24 |

### Why Random Forest Was Selected

The majority-class baseline achieved an accuracy of **0.7773**, but its Macro F1 was only **0.2187**. Random Forest achieved lower accuracy but improved Macro F1 to **0.3482**, demonstrating better performance across all four classes.

For this operational problem, identifying Major and Severe disruptions was considered more valuable than maximising accuracy by repeatedly predicting the majority class.

## Business Application

The model could support pre-departure operational planning by helping airlines:

- Identify flights with elevated disruption risk
- Prepare passenger communication earlier
- Review staffing and gate requirements
- Prioritise connection monitoring and rebooking preparation
- Support operational decisions with risk estimates

The model should be used as a decision-support tool and not as a fully automated decision system.

## Limitations

- Minority-class recall remains limited
- Only three months of flight records were analysed
- Model training used a representative sample rather than the complete dataset
- Real-time weather and operational conditions were not included
- The model uses only pre-departure schedule information
- Results may not generalise to other periods without further validation

## Repository Structure

```text
flight-arrival-disruption-prediction/
├─ README.md
├─ model1_arrival_disruption_severity.ipynb
├─ requirements.txt
├─ figures/
│  ├─ 01_operational_risk_overview.png
│  ├─ 02_model_performance_comparison.png
│  ├─ 03_unseen_test_roc_curves.png
│  ├─ 04_random_forest_confusion_matrix.png
│  └─ 05_random_forest_feature_importance.png
└─ data/
   └─ README.md
```

## Installation

This project was developed using Python 3.12.

```bash
pip install -r requirements.txt
```

Run the notebook with:

```bash
jupyter lab model1_arrival_disruption_severity.ipynb
```

## Data Availability

The flight dataset is not included because of its size and distribution restrictions.

See [`data/README.md`](data/README.md) for the expected file structure, required columns and preprocessing details.

## Technologies

- Python
- pandas
- NumPy
- scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
