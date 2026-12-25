# House price prediction

Notebooks for Kaggle's [Housing Prices Competition for Kaggle Learn Users](https://www.kaggle.com/competitions/home-data-for-ml-course): predict the sale price of 1,459 homes in Ames, Iowa, from 79 features.

- `01-housing-eda.ipynb`: charts of the price, missing values, the features most related to price, a check that the test homes look like the training homes, and a first baseline score
- `02-housing-features.ipynb`: fills the blanks, turns the ratings into numbers, adds the categories and new features, and tests the target, the two outliers and an average of GB and Ridge; writes four submission files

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
