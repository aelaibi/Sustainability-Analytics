# Project: Topic Modeling

This folder contains the project artifacts for topic modeling experiments using LDA (Python/gensim) and STM (R).

## Contents
- `Project Topic modeling with LDA.ipynb`: Jupyter Notebook implementing LDA topic modeling in Python.
- `Project Topic modeling with LDA.html`: HTML export of the LDA notebook for easy viewing.
- `Project Topic modeling with LDA.pdf`: PDF export of the LDA notebook.
- `Project Topic modeling with STM using R.ipynb`: Jupyter Notebook demonstrating STM (Structural Topic Modeling) in R via an R kernel.
- `guardian_environment_news.csv.zip`: Zipped dataset used in the notebooks.

## Getting Started
1. Create/activate a Python environment (recommended):
   - conda: `conda create -n tm-env python=3.11 -y && conda activate tm-env`
   - venv: `python -m venv .venv && source .venv/bin/activate`
2. Install Python dependencies:
   ```bash
   pip install gensim pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. (Optional) If running the STM notebook, ensure you have R and the `stm` package installed in an R environment or an R kernel for Jupyter:
   - In R: `install.packages("stm")`
   - For Jupyter R kernel: `install.packages("IRkernel"); IRkernel::installspec()`

## Running the Notebooks
- Launch Jupyter:
  ```bash
  jupyter lab
  ```
  or
  ```bash
  jupyter notebook
  ```
- Open `Project Topic modeling with LDA.ipynb` to run the Python LDA pipeline.
- Open `Project Topic modeling with STM using R.ipynb` to explore STM in R.

## Data
- `guardian_environment_news.csv.zip` is the compressed dataset. Some notebooks expect the unzipped CSV. If needed, unzip before running:
  ```bash
  unzip guardian_environment_news.csv.zip
  ```
  Make sure the CSV path in the notebooks matches the file location.

## Reproducibility Notes
- Results may vary with random seeds and preprocessing. For consistent runs, set seeds where available (e.g., in gensim LDA `random_state`, in R `set.seed()`).
- Tokenization, stopword removal, lemmatization, and bigram modeling steps are performed in-notebook; review the preprocessing cells for exact details.

## Version Control Policy
- Only files inside this `Project/` directory (and the repository-level `.gitignore`) are tracked in Git. Everything else in the repository root is ignored by design.

## Citation / References
- Gensim LDA: https://radimrehurek.com/gensim/
- STM (R): https://www.structuraltopicmodel.com/
