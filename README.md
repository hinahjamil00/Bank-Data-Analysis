## Dataset Overview

The Bank Marketing dataset is a real-world dataset from a Portuguese banking institution collected through direct marketing campaigns (phone calls).

- Total Instances: 45,211
- Features: 16 input variables + 1 target variable
- Problem Type: Binary Classification
- Target Variable: y (yes / no subscription)

## Features Include
- Client information: age, job, marital status, education
- Financial information: balance, housing loan, personal loan, default status
- Campaign information: contact type, duration, campaign count, previous outcome, pdays
- Temporal features: month, day

## Objective
To predict whether a client will subscribe to a term deposit (yes/no) using machine learning models.

## Key Challenge
- Highly imbalanced target variable (majority "no", minority "yes")
- Presence of categorical variables requiring encoding
- Potential data leakage from 'duration' feature
