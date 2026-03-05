# Building Energy Anomaly Detection

## Overview
This project detects abnormal electricity consumption patterns in buildings using machine learning. 
Energy anomalies can occur due to equipment faults, unexpected usage, or system inefficiencies. 
The goal of this project is to automatically identify such unusual patterns from building energy data.

## Dataset
The project uses the **Building Data Genome Project 2 (BDG2)** dataset.

This dataset contains:
- Energy consumption data from 1,600+ buildings
- Hourly measurements over 2 years
- Multiple energy types (electricity, gas, water, etc.)

Dataset link:
https://www.kaggle.com/datasets/claytonmiller/buildingdatagenomeproject2

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook (VS Code)

## Project Workflow
The project follows these steps:

1. Data Loading
   - Load electricity consumption data from CSV files.

2. Data Cleaning
   - Remove buildings with excessive missing values.
   - Fill remaining missing data.

3. Data Transformation
   - Convert timestamp to datetime.
   - Reshape dataset from wide format to long format.

4. Feature Engineering
   - Extract time features (hour, day of week, month).
   - Compute rolling statistics (24-hour mean and standard deviation).

5. Anomaly Detection
   - Train an **Isolation Forest** model to detect unusual electricity usage patterns.

6. Visualization
   - Plot electricity consumption over time.
   - Highlight anomalies detected by the model.

## Model Used
Isolation Forest

Isolation Forest is an unsupervised machine learning algorithm designed to detect anomalies in large datasets.

## Results
The model successfully identifies unusual electricity consumption points in the time series data.  
Detected anomalies are visualized using scatter plots on the electricity consumption graph.

## How to Run the Project

1. Clone the repository
2. Install required packages
