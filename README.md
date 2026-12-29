# Medical Insurance Cost Prediction

I used **Linear Regression** to estimate medical insurance charges and practice the steps from exploring a dataset to evaluating a model on a test set.

## What I learned

Smoking status had the strongest positive correlation with charges among the features I checked. I also compared age and BMI to see how their relationships with charges differed.

| Feature | Pearson correlation with charges |
| --- | ---: |
| Smoking status (1 = smoker) | 0.787 |
| Age | 0.298 |
| BMI | 0.196 |

These values describe associations in this dataset. They do not establish cause and effect.

## Notebook walkthrough

- **Explore the data.** Use histograms, count plots, box plots and a correlation heatmap to examine 1,338 records.
- **Prepare the features.** Remove one duplicate, encode categorical variables, create BMI groups and standardize age, BMI and number of children.
- **Explore relationships.** Calculate Pearson correlations and use chi-square tests to compare categorical features across four charge groups.
- **Train and evaluate.** Use eight features to predict `charges` with an 80/20 train-test split and `random_state=42`.

## Result

The notebook reports an **adjusted R² of 0.7980** on the test set.

For this exercise, I converted BMI and charges to integers and used the full dataset for scaling and feature analysis before splitting it. For a more reliable evaluation, I would preserve the decimals, split the data first and use only the training set to fit the scaler and select features.

## Run in Google Colab

1. Open the repository’s `.ipynb` notebook in [Google Colab]([https://colab.research.google.com/](https://colab.research.google.com/drive/1wg-0X5f8Ca2XOjjzDm-TgU-IyKPTgSwx?usp=sharing)).
2. Upload `insurance.csv` to the session using the **Files** panel. The notebook expects these columns in the CSV header.

   ```csv
   age,sex,bmi,children,smoker,region,charges
   ```

3. Select **Runtime → Run all** to generate the plots and calculate the score.

**Libraries** · pandas, NumPy, Matplotlib, Seaborn, SciPy and scikit-learn

## Learning reference

I followed the [Insurance.ipynb walkthrough on Google Colab](https://colab.research.google.com/drive/1QlZkG9BSj_JHeqcjidEuVj-gTmwxLvBi?usp=sharing) as a guided exercise. See also [Akarsh Vyas’s Machine Learning repository](https://github.com/AkarshVyas/Machine-Learning-Part-1).
