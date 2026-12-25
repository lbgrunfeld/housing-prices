# House price prediction

Notebooks for Kaggle's [Housing Prices Competition for Kaggle Learn Users](https://www.kaggle.com/competitions/home-data-for-ml-course): predict the sale price of 1,459 homes in Ames, Iowa, from 79 features.

- `01-housing-eda.ipynb`: charts of the price, missing values, the features most related to price, a check that the test homes look like the training homes, and a first baseline score

Submissions are scored on the root-mean-squared error of the log of the price (according to the competition description), so the models predict log(SalePrice).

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
