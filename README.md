Tanzanian Water Well Predictive Maintenance

Author: Faith Koech

Stakeholder: Tanzanian Ministry of Water

1. Overview

This project develops a predictive model to classify the functionality of water wells across Tanzania. By identifying wells that are Functional, Non-functional, or Functional Needs Repair, the Tanzanian Ministry of Water can transition from a reactive maintenance model to a proactive one. This ensures rural communities have consistent access to clean water while optimizing the Ministry's limited repair budget.

2. Business Understanding

Tanzania faces significant challenges in providing clean water to its population. Many water points are currently in disrepair.

The Problem: Sending repair teams to "Functional" wells is a waste of resources, while missing "Functional Needs Repair" wells leads to total infrastructure failure and water crises.

Objective: Build a classification system to act as an "Early Warning System" for well failure.

Key Metric: We prioritize the Macro F1-Score and Recall to ensure we don't ignore the minority "Needs Repair" class.

3. Data Understanding

The dataset is sourced from the Taarifa water dashboard and the Tanzanian Ministry of Water.

Records: 59,400 water points.

Features: Geographic data (lat/long), technical specs (extraction type), administrative data (funder/installer), and water quantity.

Target: status_group (Three-class classification).

4. Data Preparation & Cleaning

To ensure model integrity and prevent data leakage, a Scikit-Learn Pipeline was used.

Handling Zeros: Invalid coordinates and construction years were imputed using regional medians.

Feature Engineering: Created a well_age feature to track infrastructure decay.

Anti-Leakage Protocol: Data was split into training and testing sets before any preprocessing to ensure the model generalizes to new wells.

5. Modeling

We followed an iterative modeling process:

Baseline Model: A Decision Tree achieved 75% accuracy but struggled with high variance and catching failing pumps.

Final Model: A Random Forest Ensemble (a "Committee of Experts") improved accuracy to 81%.

Hyperparameter Tuning: Optimized the ensemble to maximize the "Catch Rate" for failing pumps.

6. Evaluation

Catch Rate (Recall): The final model improved the detection of pumps needing early repair by 126% compared to the baseline.

Reliability: Successfully identified 78% of all broken pumps correctly.

Macro F1-Score: Improved from 0.58 to 0.69, proving the model handles the minority "Needs Repair" class much more effectively than a standard approach.

7. Strategic Recommendations

The 20-Year Rule: Implement mandatory structural audits for any pump reaching 20 years of service, as the risk of failure triples at this milestone.

The "Dry Well" Protocol: Wells recorded as "Dry" have a 98% failure rate. These should be automatically scheduled for total source replacement.

Regional Hotspots: Direct 2026 maintenance budgets to the 5 geographic "hotspots" identified by our clustering analysis.
