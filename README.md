# Pre-Departure Flight Arrival Disruption Prediction

## Overview

This project predicts flight arrival disruption severity using information available before departure. The problem was formulated as a four-class classification task:

- Class 0: On-time or minor delay, below 15 minutes
- Class 1: Moderate delay, 15–29 minutes
- Class 2: Major delay, 30–89 minutes
- Class 3: Severe delay, 90 minutes or more

## My Contribution

I was responsible for Model 1, including:

- Constructing and validating the multiclass target variable
- Preventing data leakage by excluding post-departure information
- Engineering schedule, holiday, airline and geographic features
- Comparing nine feature-set configurations
- Training and tuning linear, tree-based and ensemble models
- Evaluating performance using Macro F1, class-level recall and confusion matrices

## Modelling Approach

The cleaned dataset contained 1,590,669 flights from January, February and December 2025.

A stratified sample of 120,000 flights was divided into:

- Training: 84,000
- Validation: 18,000
- Test: 18,000

The final feature set contained 17 pre-departure variables, transformed into 129 encoded features.

Models evaluated:

- SGD Logistic Classifier
- Linear SVM
- Decision Tree
- Random Forest
- Soft Voting
- Weighted Soft Voting

## Results

Random Forest was selected as the final model because it provided the best balance between overall accuracy and minority-class performance.

| Metric | Result |
|---|---:|
| Accuracy | 0.7207 |
| Macro F1 | 0.3482 |
| Macro AUC | 0.6779 |
| Severe-delay recall | 0.24 |

The majority-class baseline achieved higher accuracy (0.7773) but a substantially lower Macro F1 score (0.2187), demonstrating why accuracy alone was not appropriate for this imbalanced problem.

## Key Learning

The project demonstrates how class imbalance can create misleading accuracy results. Class-level metrics and Macro F1 were essential for evaluating whether the model identified operationally important Major and Severe delays.

## Limitations

- Minority-class recall remains limited
- The dataset covers only three months
- Modelling used a representative sample rather than the entire dataset
- Predictions use scheduled pre-departure information only
- The model should support operational decisions rather than automate them

## Business Application

The model could help airlines identify flights with elevated disruption risk and prepare passenger communication, staffing, gate management and rebooking support before departure.
