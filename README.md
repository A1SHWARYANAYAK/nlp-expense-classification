# NLP Expense Classification

A Python-based NLP classification project for categorizing transaction expenses into **Equipment, Services, and Material** using transaction descriptions.

## Overview

This project covers an end-to-end NLP/ML workflow:

* Data loading and quality assessment
* Data cleaning and standardization
* Exploratory Data Analysis (EDA)
* Text preprocessing
* Expense-category label preparation
* NLP model selection
* Character-level TF-IDF feature extraction
* Logistic Regression classification
* Leakage-controlled train/test evaluation
* Error analysis
* Production deployment considerations

## Dataset

The dataset contains transaction-level expense information with the following fields:

* `Year`
* `Debit`
* `Credit`
* `Net`
* `Remarks`

The primary predictive feature is the `Remarks` field.

The provided dataset does not contain an explicit expense-category target. Labels were therefore prepared using transparent domain-specific rules followed by manual review of ambiguous records.

## Approach

Two approaches were considered:

### 1. Character TF-IDF + Logistic Regression

Character-level TF-IDF was selected as the primary approach because the transaction remarks contain:

* Technical terminology
* Abbreviations
* Product identifiers
* Short domain-specific phrases
* Spelling variations

Character n-grams can capture these patterns efficiently while requiring relatively little computational infrastructure.

### 2. Sentence Embeddings + Logistic Regression

A semantic embedding-based approach using a pretrained Sentence Transformer was also considered as an alternative architecture.

The embedding approach provides richer semantic representations but introduces greater computational and dependency overhead. For this dataset, the character-level approach provided the better performance-to-complexity trade-off.

## Evaluation

To reduce the risk of data leakage from repeated transaction descriptions, identical `Remarks` values were grouped so that they could not appear in both the training and test sets.

Final evaluation:

| Metric   |     Result |
| -------- | ---------: |
| Accuracy | **93.48%** |
| Macro F1 | **88.45%** |

Class-level F1:

| Category  |       F1 |
| --------- | -------: |
| Equipment | **0.98** |
| Material  | **0.75** |
| Services  | **0.93** |

The lower performance for Material is primarily associated with the smaller number of labeled examples and overlap between material and service-oriented descriptions.

## Key Learnings

* Simple NLP models can perform strongly on small, domain-specific datasets.
* Character-level features are useful when text contains abbreviations, technical terms, and product identifiers.
* Accuracy alone can be misleading when classes are imbalanced; Macro F1 provides a more balanced view of performance.
* Repeated text should be considered when designing train/test splits to avoid overly optimistic evaluation.
* Ambiguous business descriptions may benefit from human review or additional structured features in production.

## Production Considerations

A production implementation could expose the trained model through a lightweight Python/FastAPI service.

Potential production improvements include:

* Input validation
* Confidence-based fallback logic
* Human review for ambiguous predictions
* Prediction and latency monitoring
* Data-drift monitoring
* Periodic retraining
* Model versioning
* Secure handling of transaction data

## Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Sentence Transformers
* Jupyter Notebook

## Files

* `AI_ML_NLP_Assignment.ipynb` — complete executable analysis notebook
* `Test_Executive_Summary.docx` — executive summary
* `data.xlsx` — source dataset used for the analysis
