# Diabetes classification with a linear SVM

An educational notebook on standardization, linear support vector machines and classification accuracy with tabular diabetes data.

## Data

Use the included [diabetes.csv](diabetes.csv). The outcome column is `Outcome`.

## Run the [notebook](diabetes_svm.ipynb)

From the repository root, activate a fresh Python environment and run

```sh
python -m pip install -r requirements.txt
python -m jupyter lab diabetes_svm.ipynb
```

Run the cells from top to bottom to regenerate the outputs.

## Interpreting the results

Inspect the feature distributions, then compare training and test accuracy. The original demonstration fits the scaler before splitting the data. Fit it on training data alone before using scores for model comparison. This is an educational exercise, unsuitable for clinical use.
