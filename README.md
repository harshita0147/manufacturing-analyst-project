# Manufacturing Defect & Predictive Maintenance Analysis

## Overview
End-to-end data analysis project using the AI4I 2020 Predictive Maintenance dataset
(10,000 machine sensor readings). Built as a portfolio project targeting Manufacturing
Analyst roles.

## Key Findings
- Overall machine failure rate: 3.39%
- L-type (low quality) products fail at 3.92% — nearly double H-type (2.09%)
- Heat Dissipation Failure (HDF) is the most common failure type
- Failed machines show 35% higher tool wear (143.8 min vs 106.7 min)
- Tool wear and torque are the strongest predictors of failure

## Model Performance
- Algorithm: Random Forest Classifier (100 trees, balanced class weights)
- Overall accuracy: 98%
- Failure class F1-score: 0.68
- Training set: 8,000 rows | Test set: 2,000 rows

## Tools Used
- Python 3, pandas, numpy
- matplotlib, seaborn
- scikit-learn

## Files
- `manufacturing_analysis.ipynb` — full analysis notebook
- `figures/` — all charts and dashboard images
- `ai4i2020.csv` — source dataset (UCI Machine Learning Repository)
