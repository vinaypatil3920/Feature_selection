#  Feature Selection in Machine Learning

A practical learning repository covering **Filter, Wrapper, and Embedded Feature Selection methods** using Python and Scikit-learn.

##  What is Feature Selection?

Feature Selection is the process of selecting the **most relevant features** from a dataset and removing irrelevant, redundant, or low-information features.

It can help to:

- Reduce model complexity
- Reduce training time
- Reduce overfitting
- Improve interpretability
- Sometimes improve model performance

---

##  Types of Feature Selection

### 1.  Filter Methods

Select features using **statistical techniques**, without depending on a Machine Learning model.

| Method | Purpose |
|---|---|
| Variance Threshold | Removes constant/low-variance features |
| Correlation | Removes highly correlated/redundant features |
| Chi-Square | Measures dependency between categorical features and target |
| Mutual Information | Measures dependency between feature and target |
| ANOVA | Measures differences between groups |

**Key idea:**  
> Fast, simple, and model-independent.

---

### 2. Wrapper Methods

Use a **Machine Learning model** to evaluate different feature subsets.

Common methods:

- **RFE** – Recursively removes less important features.
- **Sequential Feature Selection (SFS)** – Adds or removes features step-by-step based on model performance.
- **Exhaustive Feature Selection** – Evaluates possible feature combinations to find a good subset.

**Key idea:**  
> Model-driven selection, but computationally expensive.

---

### 3. Embedded Methods

Perform feature selection **during model training**.

Common methods:

- **Lasso (L1)** – Can reduce some coefficients to zero.
- **Ridge (L2)** – Shrinks coefficients but generally does not eliminate features.
- **Elastic Net** – Combines L1 and L2 regularization.
- **Random Forest Importance** – Ranks features based on tree-based importance.

**Key idea:**  
> Feature selection happens as part of the model-building process.

---

##  Quick Comparison

| Method | Model Required | Speed | Main Idea |
|---|---|---|---|
| Filter |  No |  Fast | Statistical relationship |
| Wrapper | Yes | Slow | Evaluate feature subsets |
| Embedded |  Yes |  Medium | Selection during training |

---

##  Typical Workflow

```text
Dataset
   ↓
Data Preprocessing
   ↓
Train/Test Split
   ↓
Feature Selection
   ↓
Train Model
   ↓
Evaluate Performance
   ↓
Compare Selected vs All Features
