
# Data Science Portfolio

## About Me
I am Sedra Shaik, a student at King Fahd University of Petroleum and Minerals (KFUPM). This portfolio showcases my academic projects and practical skills in data science, statistical analysis, data visualization, and machine learning.

## Project: Predicting Used-Car Listing Prices in Saudi Arabia

**Course:** ISE-291 – Introduction to Data Science  
**Semester:** Term 261  
**Project Type:** Collaborative Academic Project

### Project Overview

This project investigates the factors influencing used-car listing prices in Saudi Arabia and develops a regression-based pricing model to support buyers, sellers, and online automotive marketplaces.

### Project Objectives

- Predict used-car listing prices in Saudi Riyals (SAR).
- Identify the main factors influencing vehicle prices.
- Estimate prices for listings marked as "Negotiable".
- Provide data-driven recommendations for automotive pricing decisions.

### Dataset

The Saudi Arabia Used Cars Dataset was obtained from Kaggle and originally collected from the Syarah automotive marketplace.

- Raw observations: 8,248
- Variables: 15
- Cleaned observations used for modelling: 5,280
- Target variable: Vehicle listing price (SAR)

[Original Dataset](https://www.kaggle.com/datasets/turkibintalib/saudi-arabia-used-cars-dataset)

### Methodology

1. Data discovery and problem definition
2. Data quality assessment
3. Data cleaning and preprocessing
4. Feature engineering
5. Exploratory data analysis (EDA)
6. Statistical and correlation analysis
7. Regression model development
8. Model evaluation and selection
9. Business interpretation and recommendations

### Machine Learning Models

Three regression models were developed and compared:

- Ordinary Least Squares (OLS)
- Ridge Regression (L2 regularization)
- Lasso Regression (L1 regularization)

An 80/20 training and testing split and five-fold cross-validation were used to evaluate and select the best-performing model.

### Results

Lasso Regression was selected as the best model based on cross-validated mean squared error.

| Performance Metric | Result |
|---|---:|
| R-squared (log-price) | 0.867 |
| Cross-validation MSE | 0.0671 |
| Test MSE (log-price) | 0.0721 |
| RMSE | 22,818 SAR |
| MAE | 13,280 SAR |
| Median Absolute Percentage Error | 12.0% |
| Negotiable Listings Estimated | 2,414 |

The model achieved the project's target of a median absolute percentage error below 15–20%.

### Key Findings

- Vehicle age and mileage are negatively associated with listing prices.
- Larger engines, higher equipment levels, and luxury brands are associated with higher prices.
- Each additional year of vehicle age is associated with an estimated 10.7% decrease in price, holding other variables constant.
- Lasso retained 325 encoded variables and eliminated 136.
- The median predicted price for negotiable listings was 54,263 SAR.

### Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### My Individual Contribution

As part of the collaborative project, my contributions included:

- Executive summary and problem definition
- Data discovery and dataset assessment
- Data quality analysis
- Data cleaning and preprocessing
- Initial exploratory data analysis
- Discussion and interpretation of results
- Conclusions and recommendations
- Research and references

### Repository Contents

| File | Description |
|---|---|
| [group.ipynb](group.ipynb) | Complete project notebook, analysis, visualizations, models, and results |
| [UsedCarsSA_Unclean_EN.csv](UsedCarsSA_Unclean_EN.csv) | Original used-car dataset |
| README.md | Project documentation and portfolio overview |

### Limitations

The model predicts listing prices rather than final transaction prices. Factors such as accident history, service history, and vehicle condition are not fully represented. Predictions should therefore be treated as indicative price estimates rather than guaranteed valuations.

### Conclusion

This project demonstrates how data science and machine learning can address real-world pricing problems. It highlights the importance of data quality, statistical analysis, model evaluation, and responsible interpretation when developing practical data-driven solutions.

---
Developed as part of ISE-291: Introduction to Data Science at KFUPM.
