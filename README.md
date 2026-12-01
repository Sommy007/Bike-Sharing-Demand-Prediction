# Project Overview  
Bike-sharing systems have become an important component of modern urban transportation, providing an affordable, convenient, and environmentally friendly alternative to traditional transportation methods. These systems allow users to rent bicycles from one location and return them to another, making them particularly useful for short-distance travel and daily commuting. However, predicting bike rental demand can be challenging because the number of rentals is influenced by several factors, including weather conditions, temperature, humidity, season, time of day, and day of the week.  
Bike rental demand varies depending on temporal and environmental conditions. For instance, rental activity may increase during favorable weather conditions, peak commuting hours, and certain seasons, while adverse weather conditions and holidays may influence rental patterns differently. Understanding these relationships is important for bike-sharing operators to manage bicycle availability, improve resource allocation, and provide efficient services to users.  
This project leverages machine learning techniques to predict the total number of rented bicycles based on historical bike-sharing data from the Capital Bikeshare system in Washington, D.C., USA. By developing and evaluating regression models using the Bike Sharing Dataset, the project investigates how temporal, seasonal, and environmental factors influence bike rental demand. The results aim to demonstrate how data-driven approaches can support demand forecasting, improve operational planning, optimize bicycle distribution, and enhance the overall efficiency of bike-sharing systems.  

## Project Goal  
This project aims to apply supervised machine learning (regression) techniques to predict the hourly number of rented bikes from weather, seasonal and calendar information.  

## Variables  
**Target (Output):** Total number of rented bicycles (cnt)  

**Features (Input):**  
* season: Season (1: Winter, 2: Spring, 3: Summer, 4: Fall)
* yr: Year (0: 2011, 1: 2012)
* mnth: Month (1–12)
* hr: Hour of the day (0–23)
* holiday: Whether the day is a holiday
* weekday: Day of the week (0–6)
* workingday: Whether the day is a working day
* weathersit: Weather situation (1–4)
* temp: Normalized temperature
* atemp: Normalized feeling temperature
* hum: Normalized humidity
* windspeed: Normalized wind speed

## Excluded variables  
* instant: Record index, excluded because it does not provide meaningful predictive information
* dteday: Date column, excluded after extracting relevant temporal information where necessary
* casual: Number of rentals by casual users
* registered: Number of rentals by registered users

The variables casual and registered are excluded because their sum directly determines the target variable (cnt). Including them would introduce target leakage and result in an unrealistic assessment of model performance.  

## Data Source  
* Dataset Name: Bike Sharing Dataset
* Source: UCI Machine Learning Repository
* Author: Hadi Fanaee-T
* Institution: Laboratory of Artificial Intelligence and Decision Support (LIAAD), University of Porto
* Year: 2013
* Reference: https://doi.org/10.24432/C5W894

## Methodology
The project follows a structured machine learning workflow:
* Data Overview and Collection
* Data Preprocessing
* Exploratory Data Analysis (EDA)
* Feature Engineering and Selection
* Model Evaluation and Comparison
* Model Selection


## Key Findings 
**Demand follows the seasons:** Average hourly rentals are lowest in winter (about 111) and highest in summer (about 236), a difference of more than double. Spring (about 208) and fall (about 199) fall in between, with spring slightly higher than fall. The monthly chart shows the same shape, with rentals climbing from January to a plateau from June to September and then falling toward December. This indicates that Riding clearly increases in warmer days.  

**The hour of day is the strongest pattern, and it depends on the type of day:** Across all days, rentals bottom out at about 6 per hour at 4 a.m., rise to a morning peak of about 359 at 8 a.m., and reach the day's highest point of about 461 at 5 p.m., with 6 p.m. close behind at about 426. That's roughly a 70-fold difference between the quietest and busiest hours. Splitting by working day shows why there are two peaks. On working days there are two sharp commuter peaks (about 480 at 8 a.m. and about 525 at 5 p.m.), while on non-working days there is a single smooth midday hump peaking at about 370 around 1 p.m., typical of leisure riding. In other words, the same hour can mean very different demand depending on the type of day. 

**Demand grew from 2011 to 2012:** Average hourly rentals rose from about 144 in 2011 to about 235 in 2012, an increase of roughly 63%. This points to rising demand for the service.

**Holiday has a modest effect, and day of the week has almost none:** Average rentals on holidays (about 157) are lower than on regular days (about 190), which fits the loss of commuter trips. The weekday chart is almost flat, between about 178 and 197, so day of the week alone carries little information.

* The pairwise plots show high multicollinearity between normalized temperature (temp) and normalized feeling temperature (atemp). The two form an almost perfect diagonal line, with a correlation of about 0.99, so they carry nearly identical information. Keeping both would feed the models redundant input, which is why they were later combined into a single temp_avg feature. The target variable, cnt, has a right-skewed distribution. Most hours have low to moderate rentals, with a median of about 142, while a long tail of very busy hours reaches up to 977 and pulls the mean up to about 189. To address this, cnt was transformed with a logarithmic function to reduce the skewness. However, the models performed worse on the log-transformed target than on the original target. This shows that reducing the skewness of the target does not always improve machine learning performance, so the original scale was kept for modeling.

* Most relationships between the numerical variables and rentals are non-linear. Rentals tend to rise with temperature and fall with humidity and wind speed, but the points form wide, irregular clouds instead of clean straight lines, so no single numeric feature explains demand on its own. The model results reflect this. Linear regression, which can only fit a straight-line relationship, performed worst, with an RMSE of 122.55 and an R² of 0.511. Models that can capture non-linear patterns did progressively better: SVR reached an RMSE of 96.67 and an R² of 0.696, and KNN reached 65.28 and 0.861. Random Forest performed best, with an RMSE of 44.23 and an R² of 0.936, cutting the error by about 64% relative to linear regression. This supports the observation from the EDA that demand depends on non-linear effects and feature interactions, which tree-based models handle well.


## Tech Stack
Programming Language: Python  
Libraries: NumPy, Pandas, Matplotlib, Seaborn  
Machine Learning: Scikit-Learn  
Model Used: Linear Regression, KNN, Support Vector Machine, Random Forest  
Environment: Jupyter Notebook


