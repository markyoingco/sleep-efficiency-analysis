# Sleep Efficiency Analysis

Exploratory data analysis and multiple linear regression on the [Kaggle Sleep Efficiency Dataset](https://www.kaggle.com/datasets/equilibriumm/sleep-efficiency), which contains sleep and lifestyle records for **452 participants**.

## Overview

This project investigates factors **related to** sleep efficiency using Python. The workflow covers data cleaning, feature engineering, visualization, multicollinearity checks, and a linear regression model to predict sleep efficiency from demographic, behavioral, and sleep-stage variables.

> **Note:** This is an observational analysis. Results describe statistical associations and should not be interpreted as causal effects.

## Dataset

- **Source:** [Sleep Efficiency Dataset (Kaggle)](https://www.kaggle.com/datasets/equilibriumm/sleep-efficiency)
- **Participants:** 452
- **File:** `Sleep_Efficiency.csv` (included in this repository)

Variables include age, gender, bedtime, wakeup time, sleep duration, sleep efficiency, REM/deep/light sleep percentages, awakenings, caffeine and alcohol consumption, smoking status, and exercise frequency.

## Analysis Workflow

The notebook `SleepStudyCode.ipynb` performs the following steps:

1. **Data loading** - reads `Sleep_Efficiency.csv` from the project folder
2. **Data cleaning and missing values** - fills missing values in awakenings, caffeine consumption, alcohol consumption, and exercise frequency with `0`
3. **Datetime conversion** - converts bedtime and wakeup time to datetime, then to decimal hours for analysis
4. **Categorical encoding** - maps gender (Female = 1, Male = 0) and smoking status (Yes = 1, No = 0)
5. **Exploratory visualizations** - Seaborn/Matplotlib box plots of sleep efficiency by bedtime and wakeup hour, correlation heatmap of sleep stages, and histograms of key numeric features
6. **Outlier handling** - removes one bedtime outlier record before modeling
7. **Multicollinearity check (VIF)** - evaluates variance inflation factors for sleep-stage percentages; drops deep sleep percentage due to high VIF relative to light sleep percentage
8. **Feature transformation** - applies a square-root transform to caffeine consumption
9. **Linear regression** - trains a multiple linear regression model (80/20 train/test split, `random_state=0`) to predict sleep efficiency
10. **Model evaluation** - reports training/test R-squared, MAE, MSE, RMSE, and an OLS summary via statsmodels

## Results

The linear regression model achieves approximately **0.80 test R-squared** (training R-squared ≈ 0.80), indicating that the selected features explain a substantial share of variation in sleep efficiency on held-out data.

## Visuals

Selected plots from `SleepStudyCode.ipynb` (saved in `screenshots/`):

### Linear regression predictions

Predicted vs. actual sleep efficiency on the held-out test set.

![Linear regression predictions](screenshots/linear-regression-predictions.png)

### Sleep-stage correlation heatmap

Correlation among REM, deep, and light sleep percentages before feature selection.

![Sleep-stage correlation heatmap](screenshots/sleep-stage-correlation-heatmap.png)

### Bedtime and sleep efficiency

Distribution of sleep efficiency by bedtime hour after removing one bedtime outlier.

![Bedtime efficiency boxplot](screenshots/bedtime-efficiency-boxplot.png)

## Project Structure

```
Sleep Efficiency Analysis/
├── SleepStudyCode.ipynb   # Main analysis notebook
├── Sleep_Efficiency.csv   # Dataset
├── screenshots/           # Saved plot outputs
└── README.md
```

## Requirements

- Python 3.9+
- pandas
- matplotlib
- seaborn
- scikit-learn
- statsmodels
- scipy
- numpy
- jupyter / ipykernel (to run the notebook)

Install dependencies:

```bash
pip install pandas matplotlib seaborn scikit-learn statsmodels scipy numpy jupyter ipykernel
```

## Usage

1. Clone this repository.
2. Open `SleepStudyCode.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
3. Run all cells from top to bottom.

The notebook expects `Sleep_Efficiency.csv` in the same directory.

## License

The dataset is subject to the terms on its [Kaggle page](https://www.kaggle.com/datasets/equilibriumm/sleep-efficiency). Code in this repository is provided for educational and portfolio use.
