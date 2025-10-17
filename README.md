
# Netflix Data: Cleaning, Analysis, and Visualization

## Project Title

Netflix Data: Cleaning, Analysis, and Visualization

## Tools

Python, ML, SQL, Excel

## Domain

Data Analyst & Data Scientist

## Project Difficulty Level

Intermediate

## Dataset

* **Dataset Name:** `netflix1.csv`
* **Description:** A cleaned version of Netflix content from 2008 to 2021.
* **Content:** Movies, TV shows, and original content.
* **Download Link:** [Click here to download dataset](#)

## About Dataset

This dataset includes information about content added to Netflix from 2008 to 2021.

* Oldest content: 1925
* Newest content: 2021

The dataset has been cleaned for duplicates, nulls, unneeded columns, and invalid dates, and it is ready for analysis and visualization.

## Project Objectives

1. **Data Cleaning:** Handle missing values, duplicates, unnecessary columns, and invalid dates.
2. **Exploratory Data Analysis (EDA):**

   * Content type distribution (Movies vs TV Shows)
   * Most common genres
   * Content added over time (monthly/yearly trends)
   * Top directors with most content
   * Rating distribution
   * Top countries with most content
   * Word Cloud of movie titles
3. **Feature Engineering & ML:** Prepare numeric features for predicting content type using Random Forest.

## Steps in Project

### 1. Import Libraries

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from wordcloud import WordCloud
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix

### 2. Load Dataset

file_path = r'C:\Users\Akshitha\OneDrive\Desktop\Netflix Data Cleaning, Analysis and Visualization\netflix1.csv'
data = pd.read_csv(file_path)
data.head()

### 3. Data Cleaning

* Fill missing object columns with `'Unknown'`
* Drop duplicates
* Convert `date_added` to datetime and drop rows with invalid dates (`NaT`)
* Strip extra spaces in string columns like `type`

### 4. Exploratory Data Analysis (EDA)

* Content type distribution
* Most common genres
* Content added monthly and yearly (ensuring all months included for plotting)
* Top 10 directors
* Rating distribution
* Top countries with most content
* Word Cloud of movie titles

### 5. Feature Engineering for ML

* Identify numeric columns for ML
* Encode features using one-hot encoding if needed

### 6. Train-Test Split and ML Model

* Split data (80% train, 20% test)
* Train Random Forest Classifier
* Predict content type (`Movie`/`TV Show`)

### 7. Evaluate Model

* Accuracy
* Classification report
* Confusion matrix

### 8. Visualizations

* Countplots, bar charts, line plots for trends
* Word Cloud for movie titles

## Insights and Conclusion

* Cleaned and processed the Netflix dataset
* Identified trends in content addition and popular genres
* Highlighted top directors and countries with most content
* Built a simple ML model predicting content type based on numeric features

## Next Steps

* Advanced feature engineering (e.g., genre count, duration in minutes)
* Recommendation system or trend prediction using ML
* Interactive dashboards using Plotly or Tableau

## Dependencies

* pandas
* numpy
* matplotlib
* seaborn
* plotly
* wordcloud
* scikit-learn
* jupyterlab
* sqlalchemy
* psycopg2-binary

✅ **Updates Applied:**

1. Explicitly mention dropping invalid `date_added` rows.
2. Strip extra spaces from string columns.
3. Safer monthly release plots ensuring all months appear.
4. Fully matches your project file and polished notebook workflow.
