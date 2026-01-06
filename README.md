# Solar Flare Prediction with SVM

Binary classification of major solar flare events using a Support Vector Machine (SVM), evaluated
with True Skill Score (TSS) across multiple feature-set combinations and two time periods.

## Overview
This project predicts whether an active solar region will produce a flare above the M1.0 threshold
within the next 24 hours. The implementation evaluates how different combinations of solar activity
features affect prediction performance.

## Approach
- SVM-based binary classifier
- Evaluation with 5-fold cross-validation
- Performance measured using True Skill Score (TSS)
- Comparison of 15 feature-set combinations
- Experiments run on two temporal datasets (2010–2015, 2020–2024)

## Code
All implementation is contained in a single notebook:
