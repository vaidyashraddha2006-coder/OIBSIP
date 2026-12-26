# Iris flower classification

Oasis Infobyte · Data Science · Task 1

This project predicts whether an iris flower is setosa, versicolor or virginica from four measurements in centimetres. The notebook compares Logistic Regression and K-Nearest Neighbours (KNN), then examines the two flowers the selected model misclassified.

## Run in VS Code

1. Extract the project folder and open it in VS Code.
2. Open `Iris_Task1.ipynb` and select a Python 3 kernel. The saved notebook includes the charts, tables and findings from the original run.
3. If you need the libraries, run `%pip install -r requirements.txt` in a notebook cell with this folder open, then restart the kernel.
4. Choose **Run All**. To inspect another test flower, change `position = 0` in the prediction cell to a number from 0 to 29.

## Dataset

The notebook loads the [Iris dataset bundled with scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html) using `load_iris(as_frame=True)`. The included `iris.csv` exports the same 150 flowers for easy inspection. The notebook runs without reading the CSV or downloading data.

Each species has 50 observations. The input columns are sepal length, sepal width, petal length and petal width. The target is the species name.

## Results

The stratified split held out 30 flowers for testing and used 120 for training. Each model standardizes the features inside its pipeline. Five-fold cross-validation on the training set used macro F1, which gives equal weight to the three species.

| Model | Mean validation macro F1 | Test accuracy | Test macro F1 |
| --- | ---: | ---: | ---: |
| Logistic Regression | 0.9580 | 93.33% | 0.9333 |
| KNN with 5 neighbours | 0.9580 | 93.33% | 0.9327 |

The validation scores tied. The notebook uses the first model in the comparison, Logistic Regression, to break that tie. It correctly classified 28 of the 30 test flowers. One versicolor was labeled virginica and one virginica was labeled versicolor.

In a separate experiment, KNN with 3 neighbours reached a mean validation macro F1 of 0.9665. The notebook did not measure a separate test score for that setting.

## Demo

Compare the petal measurements in the box plots. Then show the two off-diagonal entries in the Logistic Regression confusion matrix and match them to the two rows in the mistakes table. Explain why the KNN experiment uses validation scores.
