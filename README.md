# 🚗 From Prediction to Performance

### Evaluating and Refining Machine Learning Models for Automobile Price Prediction

---

## 📌 Project Overview

How accurately can we predict automobile prices—and what happens when we move beyond a simple prediction model?

**From Prediction to Performance** explores the development, evaluation, and refinement of machine learning models for predicting automobile prices from key vehicle characteristics, including engine size, horsepower, curb weight, highway fuel efficiency, length, and width.

Rather than simply building a predictive model, this project investigates how model complexity affects predictive performance and generalisation. The analysis progresses from a baseline Linear Regression model to Polynomial Regression and pipeline-based model refinement, with each approach evaluated on unseen test data.

The results highlight an important principle in machine learning: **the most complex model is not always the best model.**

---

## 🎯 Business Problem

For automobile manufacturers, dealerships, and other stakeholders in the automotive market, understanding the factors associated with vehicle prices can support more informed pricing and product decisions.

Vehicle prices are influenced by multiple characteristics, including technical specifications, physical dimensions, performance, and fuel efficiency.

The central question addressed in this project is:

> **Can machine learning models accurately predict automobile prices from vehicle characteristics, and can model refinement improve predictive performance?**

---

## 🎯 Project Objectives

The main objectives of this project are to:

- Explore relationships between vehicle characteristics and automobile prices.
- Identify relevant features for price prediction.
- Establish a baseline using Linear Regression.
- Evaluate whether Polynomial Regression improves predictive performance.
- Investigate how increasing model complexity affects generalisation.
- Use a pipeline to systematically evaluate different polynomial degrees.
- Compare alternative models using consistent test-set metrics.
- Select the model that provides the strongest performance on unseen data.

---

## 📊 Dataset Overview

The dataset contains information on automobile characteristics and their associated prices.

The final modelling process used six selected features:

- `engine-size`
- `horsepower`
- `curb-weight`
- `highway-mpg`
- `length`
- `width`

**Target variable:**

- `price`

The dataset was divided into:

- **160 observations** for training
- **41 observations** for testing

The selected features were used consistently across the final model comparison to ensure a fair evaluation of alternative modelling approaches.

---

## 🔍 Exploratory Data Analysis

Exploratory Data Analysis (EDA) was conducted to understand the distribution of automobile prices and investigate relationships between vehicle characteristics and price.

The analysis examined:

- The distribution of automobile prices.
- Relationships between selected vehicle characteristics and price.
- Correlations among potential predictors.
- Potential non-linear relationships.
- Variables suitable for inclusion in the predictive models.

Visualisations were created using **Matplotlib** and **Seaborn** to identify patterns and support the modelling process.

---

## 🧠 Feature Selection

Six vehicle characteristics were selected as predictors of automobile price:

```text
engine-size
horsepower
curb-weight
highway-mpg
length
width