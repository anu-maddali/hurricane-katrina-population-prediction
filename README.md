# Predicting Population Recovery After Hurricane Katrina Using Machine Learning

Anu Maddali | Tufts University | CS 135

## Background

Population recovery following Hurricane Katrina was not uniform across the areas impacted by the hurricane. Some communities experienced substantial population loss, while others were able to recover and even grow in the years following the disaster.

The goal of this project was to understand whether the characteristics of communities before Hurricane Katrina could be used to predict the extent of population change in the years following the hurricane.

## Data

I used census tract-level population and housing data from the National Historical Geographic Information System (NHGIS) for 2000 and 2010. The areas of study included:

- Louisiana: Jefferson, Orleans, Plaquemines, St. Bernard, and St. Tammany parishes
- Mississippi: Hancock, Harrison, and Jackson counties

Since census tract boundaries can change between census years, I used standardized 2010 census tract boundaries to make consistent comparisons over time.

I excluded census tracts with fewer than 100 residents in 2000 because small initial populations resulted in disproportionately large percentage changes. After removing these observations and observations with missing values, the final dataset consisted of 443 census tracts.

The two predictors used in the final models were:

- Total population in 2000
- Homeownership percentage in 2000

The target variable was the percentage change in population between 2000 and 2010.

## Methodology

I implemented three regression models:

- **Linear regression:** Used as the baseline model.
- **Ridge regression:** Used to determine whether regularization could improve generalization.
- **K-nearest neighbors (KNN) regression:** Used to explore whether a nonlinear approach could improve predictions.

Rather than randomly splitting the census tracts into training and test sets, I separated the data geographically. Census tracts located near one another may share demographic, socioeconomic, and environmental characteristics, which could cause a random split to overestimate model performance.

Harrison County and St. Tammany Parish were held out for testing, resulting in 357 training observations and 86 test observations.

I also used five-fold grouped cross-validation based on county/parish membership to select the hyperparameters for ridge and KNN regression. The selected values were alpha = 100 for ridge regression and k = 100 for KNN regression.

## Results

| Model | Training RMSE | Test RMSE | Test MAE |
|---|---:|---:|---:|
| Linear Regression | 23.607 | 36.047 | 27.963 |
| Ridge Regression | 23.639 | 36.870 | 28.867 |
| KNN Regression | 23.545 | 37.734 | 29.863 |

Linear regression performed the best on the test set. Although KNN had the lowest training RMSE, this did not translate into better performance on geographically distinct areas.

All three models had higher test errors than training errors. I also found that the linear regression model tended to underpredict population change in census tracts that experienced substantial population growth.

The prediction errors varied across the two test areas:

| Geographic Area | RMSE | Mean Prediction Error (Actual - Predicted) |
|---|---:|---:|
| Harrison County | 30.521 | 9.739 |
| St. Tammany Parish | 41.045 | 32.042 |

The model underpredicted population change in both areas, but this was more pronounced in St. Tammany Parish.

## Limitations and Future Work

The results suggest that population and homeownership rates before the hurricane provide some predictive information, but these two variables alone are not enough to consistently predict population recovery across different geographic areas.

Population recovery was likely influenced by other factors that were not accounted for in the models, such as income, race, education, and the extent of hurricane-related damage. Additionally, population changes between 2000 and 2010 may include changes that were not directly related to Hurricane Katrina.

Future work could incorporate additional socioeconomic variables and measures of hurricane exposure to examine whether these improve model performance.

## Data Access

The data used in this project was obtained from IPUMS NHGIS (National Historical Geographic Information System).

The data can be accessed at https://www.nhgis.org/ by creating a free account.

The original analysis used two NHGIS data extracts containing census tract-level population, race, and housing data:

- `nhgis0007_csv.zip`
- `nhgis0014_csv.zip`

The analysis uses geographically standardized time-series data based on 2010 census tract boundaries, along with additional census data from 2000.

The original data files are not included in this repository. NHGIS assigns extract-specific filenames, so newly downloaded extracts may require changes to the file paths in the notebook.

## Running the Notebook

The original analysis was conducted using Python 3.12.13.

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Place both NHGIS ZIP files in the same directory as `population_recovery_prediction.ipynb`. The notebook automatically extracts the files during the data loading process. Open the notebook in Jupyter Notebook and execute the cells sequentially.

## Research Paper

The full methodology, experimental results, figures, and discussion are available in the repo. 

