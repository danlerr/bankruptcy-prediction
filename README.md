# Corporate Bankruptcy Prediction

Project for the *Data Analytics and Data Driven Decision* course (University of L'Aquila).

The goal is to predict whether a company will go bankrupt based on its financial indicators. It is a binary classification problem.

## Dataset

[Taiwanese Bankruptcy Prediction](https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction) (UCI Machine Learning Repository), with data from the Taiwan Economic Journal from 1999 to 2009.

- **Rows:** 6819, each with the financial data of one company in a given year
- **Columns:** 95 financial indicators and the target
- **Target (`Bankrupt?`):** 1 if the company went bankrupt, 0 otherwise
- **Class imbalance:** 220 companies went bankrupt, 3.2% of the total

## Repository contents

| File | Contents |
|---|---|
| [`data/data.csv`](data/data.csv) | the dataset |
| [`docs/dataset_description.md`](docs/dataset_description.md) | dataset description |
| [`docs/project_work_guidelines.md`](docs/project_work_guidelines.md) | project guidelines |
| [`src/main.ipynb`](src/main.ipynb) | main notebook with the analysis |

## Analysis structure

1. Dataset description
2. Data cleaning
3. Exploratory analysis
4. Main analysis: objective and methods
5. Summary of the results
6. Detailed results
7. Conclusions

## How to run the notebooks

Recommended version: Python 3.12.

```bash
git clone https://github.com/danlerr/DataAnalytics_project.git
cd DataAnalytics_project
python -m pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn ipykernel
```
