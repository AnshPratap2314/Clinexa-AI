# Clinexa AI — Clinical Problem Specification

## 1. Objective

Clinexa AI will develop an AI-assisted clinical risk prediction and triage-support system.

The initial machine learning task is sepsis risk prediction in adult critical-care patients using information available up to a defined prediction time.

## 2. Initial Target

Primary condition:

Sepsis

Future targets:

- Pneumonia
- Heart failure
- Diabetes complications

## 3. Prediction Task

Estimate the probability that an eligible patient will meet the predefined sepsis outcome within a specified future prediction horizon.

## 4. Prediction Unit

Patient encounter / clinically defined observation window.

## 5. Temporal Design

The modeling dataset will explicitly define:

- Observation window
- Prediction timestamp
- Prediction horizon

No information recorded after the prediction timestamp may be used as an input feature.

## 6. Candidate Inputs

### Demographics

- Age
- Sex

### Vital Signs

- Heart rate
- Respiratory rate
- Blood pressure
- Mean arterial pressure
- Temperature
- SpO2

### Laboratory Measurements

- WBC
- Lactate
- Creatinine
- Platelets
- Bilirubin
- Hemoglobin
- Glucose
- Other validated available measurements

### Temporal Features

Future versions may include:

- Rolling averages
- Minimum/maximum values
- Standard deviation
- Rate of change
- Trend/slope
- Delta from baseline

## 7. Clinical NLP

Future versions may extract structured clinical information from eligible clinical text using an appropriate clinical language model.

## 8. Baseline Model

Logistic Regression.

## 9. Advanced Models

- XGBoost
- LightGBM
- PyTorch LSTM for suitable temporal data

## 10. Explainability

- SHAP
- LIME where appropriate

Explanations represent model behavior/contribution and should not be interpreted as causal conclusions.

## 11. Uncertainty

Clinexa will investigate:

- Calibration
- Predictive uncertainty
- Monte Carlo dropout for suitable neural models
- Safe abstention

## 12. Evaluation

Primary:

- AUROC
- AUPRC

Secondary:

- Precision
- Recall
- F1
- Specificity

Calibration:

- Calibration curve
- Brier score

Additional:

- False-negative analysis
- Subgroup performance
- Robustness analysis

## 13. Triage

The prediction model will produce a risk estimate.

A separate triage layer will convert validated model outputs into decision-support categories.

The system will not autonomously diagnose or prescribe treatment.

## 14. Safety

Clinexa AI is a research and clinical decision-support prototype.

It requires qualified human oversight.

The system must support:

- Uncertainty handling
- Safe abstention
- Human override
- Auditability
- Model version tracking
- Privacy protection
- Fairness analysis
- Bias evaluation

## 15. Dataset

Primary candidate:

MIMIC-IV.

Dataset access, licensing, cohort construction, label definition, missingness, temporal structure, and leakage will be investigated before model training.

## 16. Data Leakage Prevention

Potential future information must not be included in model inputs.

The dataset construction process must explicitly separate:

- Input observation window
- Prediction time
- Future outcome window

## 17. Intended User

Primary:

Qualified healthcare professionals and researchers.

## 18. Intended Use

AI-assisted clinical risk assessment and research.

## 19. Non-Intended Use

Clinexa AI must not be represented as:

- An autonomous diagnostic system
- A replacement for clinicians
- An autonomous treatment recommendation system
- A validated medical device

## 20. Phase 1 Status

Project definition: Complete

Clinical problem specification: In progress

Dataset methodology: Pending

Model development: Not started