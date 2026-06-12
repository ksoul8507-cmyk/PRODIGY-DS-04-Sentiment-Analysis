# PRODIGY_DS_04 - Social Media Sentiment Analysis

## Overview

This project was completed as part of the **Prodigy InfoTech Data Science Internship**.

The objective of this task is to analyze and visualize sentiment patterns in social media data to understand public opinions and attitudes toward brands, products, and topics.

---

## Task Objective

Analyze and visualize sentiment patterns in social media data to understand public opinion and attitudes towards specific topics or brands.

---

## Dataset Description

The dataset contains social media posts labeled according to sentiment categories.

### Features

| Feature       | Description                                               |
| ------------- | --------------------------------------------------------- |
| ID            | Unique identifier                                         |
| Entity        | Brand, company, game, or topic mentioned                  |
| Sentiment     | Sentiment label (Positive, Negative, Neutral, Irrelevant) |
| Tweet_Content | Text content of the social media post                     |

### Initial Dataset Size

* Rows: 74,682
* Columns: 4

---

# Project Workflow

The project was completed in three main stages:

## 1. Data Understanding

The dataset was explored to understand its structure and identify potential data quality issues.

The following analyses were performed:

* Dataset preview
* Dataset dimensions
* Data types inspection
* Missing values analysis
* Duplicate records analysis

### Findings

* 686 missing values were found in the `Tweet_Content` column.
* 2,700 duplicate records were identified.

---

## 2. Data Cleaning

To improve data quality, the following preprocessing steps were applied:

### Missing Values Handling

Rows containing missing tweet content were removed because textual information is essential for sentiment analysis.

### Duplicate Removal

Duplicate observations were removed to avoid bias in the analysis.

### Clean Dataset

After preprocessing:

* Rows: 71,656
* Columns: 4

The cleaned dataset was exported for further analysis.

---

## 3. Exploratory Data Analysis (EDA)

Several analyses were conducted to understand sentiment patterns and user behavior.

### Sentiment Distribution

The distribution of sentiment categories was examined.

#### Key Findings

* Negative sentiment is the most frequent category.
* Positive and Neutral sentiments are also strongly represented.
* Irrelevant posts account for a smaller portion of the dataset.

### Most Discussed Entities

The most frequently mentioned brands and topics were identified.

Examples include:

* Tom Clancy's Rainbow Six
* Call of Duty
* Microsoft
* Facebook
* Verizon
* Madden NFL

### Tweet Length Analysis

A new feature named `tweet_length` was created to measure tweet size.

#### Findings

* Average tweet length ≈ 111 characters.
* Most tweets are relatively short.
* Some outliers contain significantly longer content.

### Sentiment by Entity

Sentiment distributions were compared across the most discussed entities to understand public perception.

### Tweet Length by Sentiment

Tweet lengths were analyzed across sentiment categories to identify potential differences in user expression.

### Sentiment Heatmap

A heatmap was created to visualize sentiment concentration across entities and highlight sentiment trends.

---

# Key Insights

* Negative sentiment slightly dominates social media discussions.
* User opinions are relatively balanced across sentiment categories.
* Different brands and topics generate different emotional reactions.
* Most users express their opinions through concise messages.
* Sentiment analysis provides valuable insight into public perception and engagement.

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Missingno


---

# Project Structure

```text
PRODIGY_DS_04_Sentiment_Analysis/
│
├── data/
│   ├── raw/
│   │   └── twitter_training.csv
│   │
│   └── processed/
│       └── twitter_sentiment_clean.csv
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_exploratory_data_analysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Results

The project successfully explored sentiment patterns within social media discussions and highlighted differences in public opinion across brands and topics.

The analysis demonstrates the importance of data understanding, data cleaning, and exploratory analysis before building advanced machine learning or NLP models.

---

# Future Improvements

Potential extensions of this project include:

* Text preprocessing (NLP)
* Sentiment classification using Machine Learning
* TF-IDF vectorization
* Logistic Regression
* Naive Bayes Classifier
* Random Forest Classifier
* Transformer-based models (BERT)

---

# Author

**Souleymane Konate**

Data Science Intern – Prodigy InfoTech

GitHub: https://github.com/ksoul8507-cmyk

---

# Acknowledgements

This project was completed as part of the **Prodigy InfoTech Data Science Internship Program**.
