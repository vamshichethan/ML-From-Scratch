# ML From Scratch

This repository is my machine learning learning journal. I used these notebooks and notes while studying the core ML algorithms, then reorganized the material into a cleaner project so I can keep building on it.

The goal of this repo is simple: understand the math, implement the workflow in notebooks, compare model behavior, and keep the important theory notes in one place.

## What I Practiced

- Simple linear regression and model evaluation
- Ridge and Lasso regularization
- Logistic regression with tuning
- Decision tree classification and regression
- Pre-pruning, post-pruning, and cross-validation
- Naive Bayes basics
- Random forest regression and classification
- Support Vector Regression
- Regression metrics like MAE, MSE, RMSE, R2, and adjusted R2

## Repository Structure

```text
.
|-- notebooks/   # Hands-on Jupyter notebooks I practiced with
|-- notes/       # PDF notes I used while learning each topic
|-- README.md
|-- LEARNING_LOG.md
|-- requirements.txt
`-- LICENSE
```

## Notebooks

| Notebook | Focus |
| --- | --- |
| `notebooks/linear-regression-from-scratch-practice.ipynb` | Regression workflow, scaling, cross-validation, R2 |
| `notebooks/ridge-lasso-regularization-practice.ipynb` | Regularization, Ridge, Lasso, GridSearchCV |
| `notebooks/logistic-regression-practice.ipynb` | Classification with Logistic Regression |
| `notebooks/decision-tree-classification-practice.ipynb` | Iris classification using decision trees |
| `notebooks/decision-tree-prepruning-practice.ipynb` | Decision tree pre-pruning and hyperparameters |
| `notebooks/decision-tree-regression-cross-validation.ipynb` | Decision tree regression and cross-validation |

## How To Run

Create a virtual environment, install the dependencies, and open the notebooks:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Some notebooks use the older Boston housing dataset from scikit-learn, so the requirements pin scikit-learn to a compatible version.

## My Learning Takeaways

- Regression is easier to trust after checking error metrics and residual behavior.
- Regularization helps control overfitting by shrinking coefficients.
- Cross-validation gives a better estimate than a single train-test split.
- Decision trees are easy to interpret, but they need pruning/tuning to generalize well.
- Classification reports are more useful than accuracy alone when classes are imbalanced.

## Next Improvements

- Rewrite selected algorithms manually with NumPy.
- Add fresh datasets instead of relying only on built-in examples.
- Convert the strongest notebooks into cleaner end-to-end mini projects.
- Add plots and short explanations beside each experiment.

## Note

This repo represents my learning and practice work. The PDFs are kept as study notes, while the notebooks are the parts I ran, explored, and plan to keep improving.
