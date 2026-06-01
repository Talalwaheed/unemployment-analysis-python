# Unemployment Analysis with Python

A data analysis project that examines unemployment trends over time, with a 
particular focus on the impact of the Covid-19 pandemic on employment rates. 
The project uses time series visualization, seasonal analysis, and comparative 
pre and post-Covid breakdowns to surface meaningful patterns in the data.

## Overview

Unemployment is one of the most important economic indicators, and the Covid-19 
pandemic created one of the most sudden and severe disruptions to employment in 
modern history. This project analyzes estimated unemployment rate data to 
understand how rates changed over time, which months historically see the 
highest unemployment, and how sharply the pandemic shifted the trend.

## What This Project Does

- Loads and cleans an unemployment dataset with automatic column normalization
- Converts date columns and sorts data chronologically for time series analysis
- Plots unemployment rate trends over time using line charts
- Segments data into pre-Covid and post-Covid periods for comparative analysis
- Visualizes the difference between the two periods using a side-by-side boxplot
- Breaks down average unemployment by month to identify seasonal patterns
- Builds an interactive Plotly chart for dynamic trend exploration
- Outputs clear, actionable insights based on the findings

## Key Insights

- Covid-19 caused a sharp and visible spike in unemployment beginning March 2020
- There is a significant statistical difference between pre and post-Covid 
  unemployment distributions
- Certain months consistently show higher average unemployment, suggesting 
  seasonal employment patterns
- Policy interventions should prioritize employment generation during peak 
  unemployment periods

## Tech Stack

- Python (Pandas, Matplotlib, Seaborn)
- Plotly (interactive trend visualization)
- Google Colab

## Dataset

The project works with an unemployment dataset containing date and estimated 
unemployment rate columns. It was developed using Indian regional unemployment 
data sourced from public records.

## Author

M. Talal Bin Waheed
