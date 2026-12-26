# OIBSIP · Data Science

Three projects from the Oasis Infobyte internship. Each notebook includes the code, saved charts, model comparisons and findings. The project folders contain the data, dependencies and instructions for each task.

| Project | Question | Test result |
| --- | --- | --- |
| [Task 1 · Iris classification](DataScience-Task1-IrisClassification/Iris_Task1.ipynb) | Can four flower measurements identify the species? | Logistic Regression classified 28 of 30 flowers correctly (93.33%). |
| [Task 4 · Email spam detection](DataScience-Task4-EmailSpamDetection/SpamDetection_Task4.ipynb) | How many spam messages can a filter catch while keeping legitimate messages? | Multinomial Naive Bayes caught 103 of 117 spam messages and flagged 2 of 889 legitimate messages. |
| [Task 5 · Sales prediction](DataScience-Task5-SalesPrediction/SalesPrediction_Task5.ipynb) | How well do advertising budgets predict sales across markets? | Random Forest had a mean absolute error of about 629 product units across 40 test markets. |

## Run a project

1. Open the folder for one task in VS Code with the Python and Jupyter extensions.
2. Select a Python 3 kernel. These notebooks were run with Python 3.11.
3. If needed, run `%pip install -r requirements.txt` in a notebook cell while the task folder is open, then restart the kernel.
4. Select **Run All**. Keep the CSV in the same folder as its notebook.

## Interpreting the results

The Iris notebook reports classification accuracy and macro F1. The spam notebook evaluates short SMS messages, so its scores cannot establish how well the same filter handles full emails. The sales notebook uses regression errors and R². Its feature importance measures predictive value, not the causal effect of an advertising campaign.

See each project's README for the data source, experiment details and a demonstration idea.
