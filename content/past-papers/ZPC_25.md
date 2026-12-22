---
draft: false
title: ZPC 25 
author: Evariste
math: true
tags: ["past-paper"]
---
<!--more-->
# Introduction

## Background and Importance of Customer Lifetime Value

Customer Lifetime Value (CLV) is a key financial metric used to predict
the total revenue a business can expect from a customer over the entire
duration of their relationship. By understanding CLV, companies can make
data-driven decisions regarding marketing strategies, resource
allocation, and customer service improvements. Focusing on CLV enables
businesses to identify and retain high-value customers, leading to
sustainable growth and profitability.

## Objective and Customer Segmentation

In this report, we segment customers into three distinct
categories—Gold, Silver, and Bronze—based on their transaction history
and purchasing behavior:

- **Gold**: Top-tier customers generating the highest CLV.

- **Silver**: Customers with moderate CLV, with potential for growth.

- **Bronze**: Customers with the lowest CLV, often at risk of churn.

## Business Implications of CLV Segmentation

Segmenting customers based on CLV helps businesses prioritize their
efforts and optimize resource allocation. Personalized services and
targeted interventions for each customer segment can improve customer
retention and profitability.

## Structure of the Report

This report provides a detailed analysis of customer transactions,
products, and purchases. We apply machine learning techniques to segment
customers based on their CLV. The report also explores feature
engineering, model selection, and performance evaluation to optimize
classification accuracy.

# Literature Survey

# Dataset and Preprocessing

## Dataset Description

The dataset includes various customer-related fields used to predict
CLV:

- **Transaction ID**: Unique identifier for each transaction.

- **Customer ID**: Unique identifier for each customer.

- **Personal Information**: Name, email, phone, address, etc.

- **Purchase Details**: Total purchases, total amount spent, product
  category, etc.

- **Feedback and Logistics**: Ratings, shipping method, payment method,
  etc.

The dataset contains 30 columns, offering comprehensive information
about customer behavior.

## Preprocessing

Preprocessing steps include handling missing values, removing duplicate
records, and encoding categorical columns. Additionally, features like
recency, frequency, and monetary value (RFM) were generated to measure
customer interaction.

# Methodology

Our methodology involves the following steps:

1.  **Feature Extraction**: Irrelevant columns were removed based on
    correlation with CLV.

2.  **Handling Missing Data**: Missing data were handled using mode for
    categorical columns and mean for numerical columns.

3.  **Data Encoding**: Categorical features were encoded into numerical
    representations.

4.  **Model Building**: Supervised learning was applied by segmenting
    CLV into Gold, Silver, and Bronze categories.

5.  **Model Training**: Multiple models were trained, including logistic
    regression, Naive Bayes, decision tree, and random forest.

# Evaluation

The evaluation metric for this analysis is the segmentation of customers
into three categories based on their total spending:

- **Gold**: Top 20% based on the 80th percentile.

- **Silver**: Middle 50% based on the 50th percentile.

- **Bronze**: Remaining customers.

This segmentation helps in targeted marketing and customer retention.

# Conclusion

This report highlights the importance of customer segmentation based on
CLV. By applying machine learning techniques, businesses can make
informed decisions to enhance profitability and reduce churn.

<div class="thebibliography">

9 Tarun Kumar Arya, Rohit Raj, Harshit Pal, Aryan Dhawan. “Customer
Lifetime Value Analysis." IIITD.

</div>
