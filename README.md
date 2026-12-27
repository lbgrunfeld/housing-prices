# House price prediction

Notebooks for Kaggle's [Housing Prices Competition for Kaggle Learn Users](https://www.kaggle.com/competitions/home-data-for-ml-course): predict the sale price of 1,459 homes in Ames, Iowa, from 79 features.

- `01-housing-eda.ipynb`: charts of the price, missing values, the features most related to price, a check that the test homes look like the training homes, and a first baseline score
- `02-housing-features.ipynb`: fills the blanks, turns the ratings into numbers, adds the categories and new features, and tests the target, the two outliers and an average of GB and Ridge; writes four submission files
- `03-housing-models.ipynb`: Lasso, ElasticNet and SVR, alone and averaged with gradient boosting
- `04-housing-hgb-kernels.ipynb`: HistGradientBoosting and Kernel Ridge, error correlations, and a weighted average of several models checked with nested cross-validation
- `05-housing-tuning.ipynb`: drops near-constant and unused features, tunes gradient boosting with nested cross-validation, and finds the best weighted average
- `06-housing-gb-selection.ipynb`: tunes gradient boosting on only its top 100 or top 50 columns, to make tuning faster, and averages it with SVR
- `07-housing-svr-features.ipynb`: tests smaller or cleaner column sets for SVR, one at a time (target encoding, unscaled yes/no columns, near-duplicate columns, scikit-learn's feature selectors)
- `08-housing-new-features.ipynb`: tests five new combined features (neighborhood price level, relative size, quality × total area, a quality sum); none helps
- `09-housing-gb-search.ipynb`: a 36-setting search for gradient boosting's settings, the best single model so far
- `10-housing-svr-tuning.ipynb`: a 120-setting search for SVR's settings; it finds the same settings as before
- `11-housing-hgb-tuning.ipynb`: a 36-setting search for HistGradientBoosting (not yet run: the first attempt timed out)
- `12-housing-svr-four-features.ipynb`: SVR with the four strongest new features from `08`; the two neighbourhood rates help (−$103, 14 of 15 splits)
- `13-housing-svr-location.ipynb`: two more location features for SVR (price of the most similar homes, a neighbourhood premium); both make it worse

## Results so far

Cross-validation error in dollars, on the same 15 splits (the two odd training homes dropped from training):

| Model | Error | Notebook |
|---|---|---|
| 50% tuned GB (36-setting search) + 50% SVR (near-constant columns dropped), nested check | $13,125 | 09 |
| GB, 36-setting search on its top 100 columns | $13,629 | 09 |
| SVR, near-constant columns dropped, plus the two neighbourhood rates | $13,887 | 12 |
| SVR, near-constant columns dropped | $13,935–13,990 | 05, 10 |
| GB, 12-setting search | $14,123 | 05 |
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
