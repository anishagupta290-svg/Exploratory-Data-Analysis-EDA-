 # Titanic Data Exploration & Visualization
This repository contains a comprehensive *Exploratory Data Analysis (EDA)* workflow using the classic Titanic dataset. The script demonstrates essential data science practices, ranging from initial data cleaning to advanced multivariate visualization.
## ## Project Overview
The goal of this analysis is to uncover patterns within the Titanic passenger manifest, specifically focusing on factors that influenced survival rates. It serves as a practical template for:
 * *Data Cleaning:* Handling missing values and inspecting data structures.
 * *Statistical Analysis:* Summary statistics and outlier detection using Z-scores.
 * *Visualization:* Using Seaborn and Matplotlib to create informative plots.
## ## Key Features & Implementation
### 1. Data Cleaning & Inspection
The script begins by loading the dataset and performing a health check.
 * *Initial Inspection:* Checks the shape, data types, and null counts.
 * *Simple Imputation:* Fills missing Age values with the *median* and Embarked values with the *mode* to maintain dataset integrity.
### 2. Distribution Analysis
Understanding the spread of individual variables:
 * *Univariate:* Histograms with Kernel Density Estimates (KDE) for age.
 * *Bivariate:* Boxplots comparing Fare across different Pclass levels.
 * *Categorical:* Countplots to visualize survival distributions across genders.
### 3. Correlation & Relationships
Exploring how variables interact:
 * *Heatmaps:* A correlation matrix to identify linear relationships between numerical features.
 * *Cross-Tabulation:* Normalizing data to find the exact percentage of survival per passenger class.
### 4. Outlier Detection
Identifying data points that significantly deviate from the norm:
 * *Visual Detection:* Using boxplots for the Fare column.
 * *Statistical Detection:* Implementing *Z-Score analysis* from scipy.stats to flag entries more than 3 standard deviations from the mean.
### 5. Advanced Visualizations
 * *Faceted Analysis:* Using FacetGrid to compare age distributions across survival status and passenger class simultaneously.
 * *Pairplots:* A high-level view of multivariate relationships and class separations.
## ## Prerequisites
To run this script, you will need the following Python libraries:
bash
pip install pandas numpy seaborn matplotlib scipy


## ## Usage
 1. Place your titanic.csv file in the root directory (or use sns.load_dataset('titanic')).
 2. Run the script:
   python
   python eda_analysis.py
   
   
 3. *Pro Tip:* For an even deeper, automated analysis, the script includes a commented-out section for ydata-profiling which generates a full HTML report of the data.
## ## Summary of Findings (Example)
Based on the code structure, the analysis focuses on the *"Women and Children First"* protocol and the impact of *Socio-economic Status* (Class) on survival probability.


