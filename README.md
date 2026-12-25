# House price prediction

Notebooks for Kaggle's [Housing Prices Competition for Kaggle Learn Users](https://www.kaggle.com/competitions/home-data-for-ml-course): predict the sale price of 1,459 homes in Ames, Iowa, from 79 features.

- `01-housing-eda.ipynb`: charts of the price, missing values, the features most related to price, a check that the test homes look like the training homes, and a first baseline score
- `02-housing-features.ipynb`: fills the blanks, turns the ratings into numbers, adds the categories and new features, and tests the target, the two outliers and an average of GB and Ridge; writes four submission files
- `03-housing-models.ipynb`: Lasso, ElasticNet and SVR, alone and averaged with gradient boosting
- `04-housing-hgb-kernels.ipynb`: HistGradientBoosting and Kernel Ridge, error correlations, and a weighted average of several models checked with nested cross-validation
- `05-housing-tuning.ipynb`: drops near-constant and unused features, tunes gradient boosting with nested cross-validation, and finds the best weighted average
- `06-housing-gb-selection.ipynb`: tunes gradient boosting on only its top 100 or top 50 columns, to make tuning faster, and averages it with SVR
- `07-housing-svr-features.ipynb`: tests smaller or cleaner column sets for SVR, one at a time (target encoding, unscaled yes/no columns)

## Results so far

Cross-validation error in dollars, on the same 15 splits (the two odd training homes dropped from training):

| Model | Error | Notebook |
|---|---|---|
| 40% tuned GB (top 100 columns) + 60% SVR (near-constant columns dropped), nested check | $13,237 | 06 |
| SVR, near-constant columns dropped | $13,990 | 05 |
| GB, tuned | $14,123 | 05 |
| GB, untuned | $14,433 | 02 |
| Kaggle's sample submission (Kaggle score) | $59,347 | |

The submission files are saved in `submissions/`, which isn't included in this repository.

Submissions are scored on the **mean absolute error** in dollars (lower is better). The competition description says log RMSE, but Kaggle's sample submission scored 59,347, which can only be dollars. The models predict log(SalePrice), which suits skewed prices, and are judged on the error in dollars.

## Setup (Windows, Python 3.13)

1. Create an environment and install the packages:

   ```powershell
   py -3.13 -m venv .venv
   .venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

2. Download the data from the [competition's data page](https://www.kaggle.com/competitions/home-data-for-ml-course/data) and unzip it into a `data` folder next to the notebooks. The data isn't included in this repository.

3. Start Jupyter and run the notebooks:

   ```powershell
   .venv\Scripts\python.exe -m jupyter lab
   ```
