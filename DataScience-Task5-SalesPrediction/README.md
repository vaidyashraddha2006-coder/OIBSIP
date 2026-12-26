# Sales prediction using Python

Oasis Infobyte · Data Science · Task 5

How accurately can three advertising budgets predict product sales in a new market? This notebook compares Linear Regression with a 200-tree Random Forest using data from 200 markets.

## Run in VS Code

1. Extract the project folder. Keep `Advertising.csv` and `SalesPrediction_Task5.ipynb` together.
2. Open the extracted folder in VS Code with the Microsoft Python and Jupyter extensions installed.
3. Open the notebook and select a Python 3 kernel. The environment used for the Iris notebook should work here.
4. Select **Run All**. If a package is missing, run `%pip install -r requirements.txt` in a notebook cell with this folder open. Restart the kernel, then run all cells again.
5. In section 8, edit the three budgets in dollars and run that cell. The example prints the total spend and predicted number of products sold.

## Data

The [Advertising dataset](https://www.statlearning.com/resources-python) accompanies *An Introduction to Statistical Learning* by James, Witten, Hastie and Tibshirani. Data obtained from the [public CSV mirror](https://raw.githubusercontent.com/justmarkham/scikit-learn-videos/master/data/Advertising.csv) maintained by Kevin Markham. The included file omits the original row number. No other columns are removed.

| Column | Meaning | Unit |
| --- | --- | --- |
| TV | Television advertising budget | Thousand USD |
| Radio | Radio advertising budget | Thousand USD |
| Newspaper | Newspaper advertising budget | Thousand USD |
| Sales | Product sales in one market | Thousand units |

## Evaluation

The models use the same 160 training markets and 40 test markets. Five-fold cross-validation on the training data selects the model with the lowest mean RMSE. The test set measures how well each model predicts unseen markets. The split and tree sampling use random seed 42.

| Model | Test MAE | Test RMSE | Test R² |
| --- | ---: | ---: | ---: |
| Linear Regression | 1.4608 | 1.7816 | 0.8994 |
| Random Forest | 0.6289 | 0.7577 | 0.9818 |

Both error measures are in thousands of units. Random Forest missed by about 629 units per market on average. Shuffling TV budgets caused the largest rise in error. This tells us the model relied most on TV spending. It does not establish the effect of changing an advertising budget.

## Demonstration

Show one scatter plot and explain the axes. Compare the two test errors, point to one large residual and explain the direction of the mistake. Finally, change the mix of spending while keeping the total budget fixed and compare the two predictions.
