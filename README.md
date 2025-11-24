# 📘 Machine Learning Learning Journey
Welcome!
This repository documents my personal journey into Machine Learning (ML).
I’m building, training, and evaluating various ML models using different datasets while learning the core concepts behind them.
The goal of this project is to practice, experiment, and understand how machine learning works — from data preprocessing to model evaluation and visualization.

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
