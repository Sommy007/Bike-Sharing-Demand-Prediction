# Project Overview  
Bike-sharing systems have become an important component of modern urban transportation, providing an affordable, convenient, and environmentally friendly alternative to traditional transportation methods. These systems allow users to rent bicycles from one location and return them to another, making them particularly useful for short-distance travel and daily commuting. However, predicting bike rental demand can be challenging because the number of rentals is influenced by several factors, including weather conditions, temperature, humidity, season, time of day, and day of the week.  
Bike rental demand varies depending on temporal and environmental conditions. For instance, rental activity may increase during favorable weather conditions, peak commuting hours, and certain seasons, while adverse weather conditions and holidays may influence rental patterns differently. Understanding these relationships is important for bike-sharing operators to manage bicycle availability, improve resource allocation, and provide efficient services to users.  
This project leverages machine learning techniques to predict the total number of rented bicycles based on historical bike-sharing data from the Capital Bikeshare system in Washington, D.C., USA. By developing and evaluating regression models using the Bike Sharing Dataset, the project investigates how temporal, seasonal, and environmental factors influence bike rental demand. The results aim to demonstrate how data-driven approaches can support demand forecasting, improve operational planning, optimize bicycle distribution, and enhance the overall efficiency of bike-sharing systems.  

## Project Goal  
This project aims to apply supervised machine learning (regression) techniques to predict the hourly number of rented bikes from weather, seasonal and calendar information.  

## Variables  
**Target (Output):** Total number of rented bicycles (cnt)  

**Features (Input):**  
* season: Season (1: Spring, 2: Summer, 3: Fall, 4: Winter)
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



## Tech Stack
Programming Language: Python  
Libraries: NumPy, Pandas, Matplotlib, Seaborn  
Machine Learning: Scikit-Learn  
Model Used: Linear Regression, KNN, Support Vector Machine, Random Forest
Environment: Jupyter Notebook


