# Foundations-of-Data-Science-final-project
How well can we predict orange juice brand choice when customer loyalty is unknown?

Team (DS Pair):
- Nguyen Bich Quyen Le
- Parinita Raghavan Subodh

Project Overview: Predicting Orange Juice Brand Choice
This repository contains our end-to-end econometric and machine learning analysis predicting consumer brand choice between Citrus Hill (CH) and Minute Maid (MM) using supermarket scanner data (`OJ.csv`).

Repository Structure
- `OJ_Question_B.qmd`: Main Quarto analysis report covering Questions 1, 2, and 3.
- `Question_B_slides.html`: The presentation slides for our oral presentation.
- `OJ.csv`: Dataset used for the analysis.
  
Phase 1: Exploratory Data Analysis & Feature Engineering

Exploration revealed that raw shelf prices in isolation barely correlate with brand choice (r=+0.02). However, combining them into a symmetric log-price ratio (relative_price = log(PriceCH / PriceMM)) captures direct price competition (r=−0.16). To prevent data leakage and the dummy variable trap, nominal store labels (StoreID) were one-hot encoded with Store 1 as the reference baseline, and exact duplicate transactions were removed prior to a stratified 80/20 train/test split.

Phase 2: Statistical Inference and Odds Ratios

To understand economic elasticities, we estimated an unpenalized maximum-likelihood logistic model. The results confirm that a 10% increase in the relative price of Citrus Hill multiplies the odds of purchasing CH by 0.49 (halving its odds), while store-level baseline preferences vary significantly (e.g., Store 4 exhibits 
4.1× higher odds of purchasing CH compared to Store 1). We established that these parameters represent observational associations rather than causal elasticities due to store-managed pricing and unobserved confounders like brand loyalty. Cross-validation proved our model outperforms a naive class-proportion reference predictor across all folds (0.583 vs 0.668 log loss).

Phase 3: Machine Learning Workflow & Model Comparison

We audited a flawed machine learning pipeline that suffered from data leakage, unconstrained polynomial expansion on binary dummies, and the inclusion of forbidden loyalty metrics (LoyalCH). Our corrected workflow implemented modular preprocessors inside Scikit-Learn pipelines to isolate continuous interactions from binary indicators. We compared five candidate models via 5-fold cross-validation. Although a Tuned Random Forest achieved a marginally lower CV log loss (0.578), its performance landed within the margin of random fold noise (±0.035) compared to the simple Q2 baseline (0.583).

We selected the unpenalized Q2 model as our final champion, which generalized cleanly to the untouched test set (0.584 log loss, 69% accuracy). A test-set confusion matrix revealed the model's primary limitation: without individual loyalty history, it struggles with asymmetric classification, misclassifying over half of Minute Maid buyers as Citrus Hill due to CH's higher baseline market share.

Work division:

Question 1 & Question 2 (Led primarily by Parinita):
-Focused on Exploratory Data Analysis (EDA), visual summaries (share_plot, log-odds pricing trends), data hygiene (checking missing values, auditing redundant columns), and Statistical Inference (fitting unpenalized maximum-likelihood models via statsmodels to extract rigorous p-values, confidence intervals, and economic Odds Ratios).

Question 3 & Model Benchmarking (Led primarily by Queen):
-Focused on Machine Learning Engineering & Out-of-Sample Validation (critiquing the flawed ML pipeline, building leakage-free Pipelines and ColumnTransformers, tuning hyperparameters via GridSearchCV across 5 folds, managing model complexity/overfitting, evaluating against a baseline DummyClassifier, and executing final test-set evaluation and confusion matrix diagnostics).

Key distinctions and points related to project: linear vs logistic regression, log-odds, CI interval, outlier, pipeline building, finalizing and choosing final model for prediction by weighing between the achievement in the train set and the economic plausability of the model to a supermarket, and the use of relevant diagrams and graphs for each of the phases.
