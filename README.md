# ML — Learning Machine Learning

Welcome — this repository is my playground for learning machine learning. I use Jupyter Notebooks to experiment with datasets, implement and compare different models, and practice data processing and evaluation. The goal is to build understanding through hands-on examples and clear, repeatable notebooks.

## What you'll find here
- Jupyter Notebooks with walkthroughs and experiments.
- Examples using a variety of models: linear models, k-NN, decision trees, random forests, gradient boosting, SVMs, and scikit-learn's simple neural-network interfaces.
- Experiments on standard datasets (Iris, digits, diabetes, synthetic datasets) and on custom CSV datasets.
- Data exploration and preprocessing with pandas and numpy.
- Visualizations with matplotlib / seaborn and helper plots from mglearn.
- Saving and loading trained models for reproducibility.

## Key libraries used
- scikit-learn (sklearn)
- mglearn (visualization helpers used in many tutorials)
- pandas
- numpy
- matplotlib, seaborn
- joblib / pickle (for model dump/load)
- Jupyter Notebook / JupyterLab

(Notes: I sometimes typed "dumpy" by mistake — the correct library name is `numpy`.)

## Repository structure (example)
- notebooks/                  — Jupyter notebooks (main content)
- data/                       — datasets (small CSVs or links)
- models/                     — serialized trained models (joblib / pickle)
- requirements.txt            — Python dependencies
- README.md                   — this file

If a folder is missing, look in the repository root — notebooks may be at the repo root.

## Quick start

1. Create and activate a virtual environment (recommended)
   - Using venv:
     python -m venv .venv
     source .venv/bin/activate   # macOS / Linux
     .venv\Scripts\activate      # Windows

   - Or using conda:
     conda create -n ml-env python=3.10
     conda activate ml-env

2. Install dependencies
   pip install -r requirements.txt

   If you don't have a requirements file, a minimal install is:
   pip install numpy pandas scikit-learn mglearn matplotlib seaborn jupyterlab joblib

3. Run Jupyter
   jupyter lab
   or
   jupyter notebook

4. Open the notebooks and run cells to reproduce experiments.

## Example: train and save a simple classifier

```python
import numpy as np
import pandas as pd
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report
import joblib

# Load data
X, y = load_iris(return_X_y=True)

# Split
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=0)

# Train
clf = RandomForestClassifier(n_estimators=100, random_state=0)
clf.fit(X_train, y_train)

# Evaluate
preds = clf.predict(X_test)
print(classification_report(y_test, preds))

# Save
joblib.dump(clf, "models/rf_iris.joblib")
```

## Notebooks & experiments (examples)
- 01-data-exploration.ipynb — pandas + EDA recipes
- 02-classification-basics.ipynb — k-NN, logistic regression, decision trees
- 03-ensembles-and-optimization.ipynb — random forests, gradient boosting, hyperparameter tuning
- 04-dimensionality-reduction.ipynb — PCA, t-SNE visualizations
- 05-model-persistence.ipynb — saving & loading models (joblib/pickle)

(Notebook filenames may vary — check the repository to see the exact names.)

## Tips & learning goals
- Focus on reproducible notebooks: clear cell order, explicit random_state, and saved models.
- Start with simple baseline models before moving to more complex ones.
- Practice proper train/validation/test splits and use cross-validation for robust evaluation.
- Keep small, well-documented experiments so results are easy to compare.

## Contributing / feedback
This repo is primarily for my learning, but I welcome suggestions. If you find errors or have ideas for experiments, open an issue or submit a PR.

## License
This repository is for personal learning. Add a license file if you want to reuse or share code more formally (MIT, Apache-2.0, etc.).

---

Thanks for stopping by — I'm continuously adding notebooks and experiments as I learn. Follow along and feel free to reach out!
