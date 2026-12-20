<!-- ENRICHED_LAYOUT -->
# 🤖 Machine Learning Interview Questions & Approach

[🏠 Master Index](../../README.md) | [⭐ Cerebral Palsy Top Links](../../cerebral-palsy-top-links.md) | [← Previous: Data Science Interview Topics](./data-science-interview-topics.md) | [🔗 AI & CV Links](../../01-ai-ml-computer-vision/links.md)

![ml-interview-qa.md Banner](https://img.shields.io/badge/Organized%20Guides%20%26%20Notes-Ml%20Interview%20Qa-14b8a6?style=for-the-badge)

<details open>
<summary>📑 Table of Contents (Open / Closed)</summary>

- [Overview](#overview)
- [Folder Tree](#folder-tree)
- [Quick Bash Setup](#quick-bash-setup)

</details>

## Overview

This guide distills structured notes, roadmaps, and references from your workspace into a clean, readable format ready to apply to software engineering, data science, and Cerebral Palsy projects.

## Folder Tree

```text
ai-and-data-science/
├── ai-books-and-courses.md
├── ai-foundations-roadmap.md
├── ai-project-ideas.md
├── data-science-core-concepts.md
├── data-science-interview-topics.md
├── ml-accuracy-and-data-science-projects.md
└── ml-interview-qa.md  <-- (this file)
```

## Quick Bash Setup

```bash
ls -la d:/Resourses/guides/
```

> Source: `Important questions to ace your machine learning interview with an approach to answer.txt`

1. **Machine Learning Project Lifecycle**
   - Define the problem → Gather & preprocess data → Choose & train a model → Evaluate performance → Tune & optimize → Deploy & maintain.
2. **Supervised vs. Unsupervised Learning**
   - *Supervised:* Uses labeled data (e.g., classifying gait patterns or predicting outcomes).
   - *Unsupervised:* Uses unlabeled data to discover clusters or hidden patterns.
3. **Evaluation Metrics for Regression**
   - Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), $R^2$ (coefficient of determination).
4. **Overfitting and Prevention**
   - *Overfitting:* Model memorizes noise instead of the underlying pattern.
   - *Prevention:* Simpler models, cross-validation, regularization.
5. **Bias-Variance Tradeoff**
   - Balancing underfitting (high bias) and overfitting (high variance) to reach optimal generalization.
6. **Cross-Validation**
   - Splitting data into multiple folds/subsets for training and validation to reliably estimate generalization.
7. **Feature Selection Techniques**
   - *Filter methods:* Correlation analysis.
   - *Wrapper methods:* Recursive Feature Elimination (RFE).
   - *Embedded methods:* Lasso regularization.
8. **Assumptions of Linear Regression**
   - Linearity, independence of errors, homoscedasticity (constant variance), no multicollinearity.
9. **Regularization in Linear Models**
   - Adds a penalty term to the loss function to shrink coefficients and prevent overfitting.
10. **Classification vs. Regression**
    - *Classification:* Predicts discrete categories/labels.
    - *Regression:* Predicts continuous numerical values.
11. **Dimensionality Reduction Algorithms**
    - Principal Component Analysis (PCA), t-Distributed Stochastic Neighbor Embedding (t-SNE).
12. **Decision Tree**
    - Tree structure where internal nodes test features, branches represent decisions, and leaves hold outcomes.
13. **Ensemble Methods**
    - Combine multiple models to improve accuracy and robustness (e.g., Random Forest, Gradient Boosting).
14. **Handling Missing or Corrupted Data**
    - Imputation (e.g., mean/median), dropping incomplete rows/columns, or using algorithms robust to missing values.
15. **Kernels in Support Vector Machines (SVM)**
    - Linear kernel, Polynomial kernel, Radial Basis Function (RBF) kernel.
