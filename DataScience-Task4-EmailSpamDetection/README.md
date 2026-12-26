# Email spam detection with machine learning

Oasis Infobyte · Data Science · Task 4

Compare two text classifiers on short messages. The project uses the SMS dataset suggested by the task guide. A real email evaluation would require an independent labeled email collection.

## Run the notebook in VS Code

1. Extract this folder into your OIBSIP project and keep the CSV beside the notebook.
2. Open `SpamDetection_Task4.ipynb` and select the Python kernel used for the Iris and Sales projects.
3. Choose **Run All**. If a library is missing, open this folder and run `%pip install -r requirements.txt` in a notebook cell. Restart the kernel and rerun the notebook.
4. In section 8, edit the two example strings and run that cell again. Use fictional messages and explain the results in your own words.

## Data and attribution

Almeida, T. and Hidalgo, J. (2011). [SMS Spam Collection](https://doi.org/10.24432/C5CC84). UCI Machine Learning Repository. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The included `sms_words.csv` is adapted from the [public TSV copy](https://raw.githubusercontent.com/justmarkham/pycon-2016-tutorial/master/data/sms.tsv). Each of the 5,574 rows holds a label and a sorted list of word tokens. The adaptation joins continuation lines, replaces number sequences and common web or email addresses with tokens, strips punctuation, and sorts words before distributing the data. Sorting preserves term counts while removing the original sentence order. Do not use this derivative for phrase or sequence models.

After cleaning, 21 messages had no usable words and 523 repeated rows were removed. The stratified split reserved 1,006 of 5,030 distinct examples for testing. The training data alone determined the TF-IDF vocabulary and the model choice, using five-fold cross-validation with spam F1 as the selection metric.

## Test results

| Model | Accuracy | Spam precision | Spam recall | Spam F1 |
| --- | ---: | ---: | ---: | ---: |
| Multinomial Naive Bayes | 98.41% | 98.10% | 88.03% | 0.9279 |
| Logistic Regression | 96.32% | 78.57% | 94.02% | 0.8560 |

Naive Bayes caught 103 spam messages, missed 14, and flagged two legitimate messages. Logistic Regression caught 110, missed seven, and flagged 30 legitimate messages. The selected classifier is a classroom example. It cannot confirm the safety of an email or a website.

## Short demo

Show the class counts and explain why accuracy alone is misleading. Compare the word clouds. Read the false positives and missed spam from the matrices. Finally, try a meeting reminder and a promotional message. Explain which mistake you would most want to avoid and why.
