# 🪙 Multimodal Crypto Analytics & AI Sentiment Pipeline

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This project showcases a production-ready, multi-source cloud ingestion and machine learning framework designed for highly volatile financial instruments. It programmatically extracts data from distinct cloud APIs—aggregating real-time Bitcoin pricing statistics with alternative alternative API human sentiment metrics (the Crypto Fear & Greed Index).

Using these combined records, the pipeline engineers trend volatility indicators and trains an advanced Gradient Boosting Machine Learning architecture to simulate a 7-day future price prediction model.

## 🛠️ Tech Stack & Key Technical Competencies
* **Cloud Infrastructure Ingestion:** Handling dual asynchronous web rest calls (YFinance engine and historical JSON endpoint aggregators).
* **Advanced Data Engineering & Time-Series Analytics:** Time-alignment index normalization, structural rolling trend evaluation, and multi-axis statistical modeling.
* **Predictive AI Modeling:** Implementing boosting paradigms (`GradientBoostingRegressor`) structured specifically around chronological testing partitions to eliminate production context bias.

## 🏗️ Technical Pipeline Workflow

### 1. Multi-Channel Data Ingestion
Simultaneously requests structured financial values alongside web JSON behavioral sentiments. Safely realigns disjointed data indices chronologically without causing row misalignment.

### 2. Feature & Volatility Analytics
Calculates relative dynamic risk variables across shifting window spans (7-day and 30-day asset price variances) along with unified moving averages to filter background marketplace static noise.

### 3. Chronological Gradient Boost Modeling
Employs a custom-tuned Ensemble Boosting network. Features are split linearly through time (omitting generalized random shuffling) to showcase real-world model deployment integrity.

## 🚀 Deployment Instructions

1. Open a blank environment within **Google Colab**.
2. Copy and paste the script structure, then trigger **Runtime > Run All**.
3. Review performance parameters via the dynamic multi-axis data visualization outputs.

## 📊 Analytics Visualization Outputs
The environment provides two custom structural graphs:
1. **Dynamic Correlation Multi-Plot:** Displays asset movement trends tracking hand-in-hand with human behavioral sentiment shifts.
2. **AI Valuation Performance Output:** Compares real asset movements over test intervals against algorithmic model forecasts.
