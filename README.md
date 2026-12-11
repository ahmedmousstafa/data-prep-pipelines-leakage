# Titanic data preparation and leakage

Open `data_prep_pipeline.ipynb` to see the raw missing-value counts, the IQR check, the assembled Pipeline and the five-fold accuracy table. The dataset is included so the notebook can run offline after installation.

## Run locally
From this folder with Python 3.12:

```sh
python -m pip install -r requirements.txt
python -m jupyter lab data_prep_pipeline.ipynb
```

Select the Python kernel and choose Run All Cells. Mean validation accuracy in the saved run was 0.923 with the deliberate ticket encoding bug and 0.809 with fold-local preprocessing.

## Sources
- [Titanic CSV, Data Science Dojo mirror](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv). The code license applies to the notebook, not the third-party dataset.
- [scikit-learn guide to leakage](https://scikit-learn.org/stable/common_pitfalls.html)
- [TargetEncoder and internal cross-fitting](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.TargetEncoder.html)
