# IMDb Movies Data Analysis

## Overview

An end-to-end **Exploratory Data Analysis (EDA)** project analyzing **19,808 IMDb movies spanning 114 years** using Python. The project covers data cleaning, transformation, feature engineering, visualization, and **20+ analytical/business problems** to uncover patterns in movie ratings, genres, revenue, directors, actors, and audience engagement.

---

## Tech Stack

* **Python**
* **Pandas** — Data cleaning, transformation, filtering, grouping, and aggregation
* **Matplotlib** — Data visualization
* **Seaborn** — Statistical and exploratory visualization
* **Jupyter Notebook**

---

## Dataset Overview

| Metric               |          Value |
| -------------------- | -------------: |
| Total Movies         |     **19,808** |
| Features             |         **14** |
| Release Period       |  **1894–2022** |
| Years Represented    |        **114** |
| Average IMDb Rating  |       **6.04** |
| Highest IMDb Rating  |        **9.7** |
| Average Duration     | **101.78 min** |
| Average Votes        |      **36.9K** |
| Maximum Votes        |     **2.57M+** |
| Average Gross Income |    **$16.82M** |
| Maximum Gross Income |   **$936.66M** |

---

## Project Workflow

```text
Data Collection
      ↓
Data Understanding
      ↓
Data Cleaning & Preprocessing
      ↓
Feature Engineering
      ↓
Exploratory Data Analysis
      ↓
Business Problem Solving
      ↓
Data Visualization
      ↓
Insights & Conclusions
```

---

## Data Cleaning & Preprocessing

The raw IMDb dataset was cleaned and transformed before performing the analysis.

Key operations included:

* Converted movie **duration** into numerical format.
* Cleaned and converted **votes** into numeric values.
* Removed unwanted characters from **gross income** and converted it into numerical format.
* Inspected missing values, duplicates, data types, and descriptive statistics.
* Split multi-value **genre** and **actor** fields for detailed analysis.
* Created additional features such as **actor count**, **hit status**, and **sequel indicators** for advanced analysis.

---

## Business Problems Solved

The analysis answers **20+ business and analytical questions**, including:

* Which movies can be classified as **Hidden Gems**?
* Which movies are potentially **Overhyped**?
* Which genres are the most popular and profitable?
* Which genres receive the highest IMDb ratings?
* Which directors generate the highest total revenue?
* Which actors appear in the most movies?
* Which **Director + Actor duo** collaborates most frequently?
* Do longer movies receive better ratings?
* Is there a relationship between **audience votes and revenue**?
* Do movies with larger casts generate more revenue?
* Which directors have the highest **Hit Rate**?
* Do sequels perform better financially?
* Which genres perform well for debut directors?
* Which movie characteristics could support a **data-driven funding decision**?

---

## Key Insights

### Genre Performance

**Drama** was the most frequently occurring genre with approximately **9,655 movies**, followed by:

| Genre    |    Movies |
| -------- | --------: |
| Drama    | **9,655** |
| Action   | **5,290** |
| Crime    | **5,244** |
| Comedy   | **4,641** |
| Thriller | **4,231** |

**Documentary** achieved one of the highest average IMDb ratings at approximately **7.19**.

From a revenue perspective, **Animation** recorded an average gross income of approximately **$44.96M**, followed by **Adventure at $42.02M**.

---

### Director Performance

**Clint Eastwood** and **Alfred Hitchcock** were among the most prolific directors, with **38 movies each**.

**Steven Spielberg** emerged as the leading director by cumulative gross income, generating approximately **$4.25B** across movies represented in the dataset.

---

### Actor Analysis

**Nicolas Cage** appeared most frequently in the dataset with **76 movies**, followed by:

* Samuel L. Jackson — **72**
* Bruce Willis — **71**
* John Wayne — **71**
* Robert De Niro — **62**

---

### Audience Engagement vs Revenue

The correlation between **movie votes and gross income was approximately 0.63**, indicating a moderately strong positive relationship.

This suggests that movies receiving greater audience engagement also tend to generate higher revenue.

---

### Sequel Performance

The analysis used numbered movie titles as a proxy for identifying sequels.

* Average gross of sequel-proxy movies: **$29.75M**
* Average gross of non-sequel movies: **$16.16M**

Sequel-proxy movies therefore generated approximately **84% higher average gross income** in the analyzed dataset.

---

### Cast Size Analysis

Movies with **4 listed actors** generated approximately **$16.96M average gross income**, substantially higher than movies with fewer listed actors in the dataset.

This analysis explores whether larger principal casts are associated with stronger financial performance.

---

### Movie Industry Trends

Movie production changed significantly across the analyzed **114-year period**.

The dataset recorded **736 movies in 2018**, making it one of the highest movie-release years represented in the analysis.

The year **2021** generated approximately **$20.45B in total gross income**, the highest yearly total identified in the dataset.

---

## Data Visualization

The project uses **Matplotlib and Seaborn** to visualize important trends and relationships, including:

* IMDb rating distribution
* Movie releases over time
* Average IMDb rating by year
* Top actors by movie appearances
* Year vs. rating relationship
* Gross income distribution
* Votes distribution
* Rating, votes, and revenue correlations
* Numerical feature correlation heatmap

---

## Correlation Analysis

A correlation heatmap was used to examine relationships among numerical features such as:

**Rating • Votes • Gross Income • Duration • Release Year**

One of the strongest business-relevant relationships identified was between **votes and gross income (~0.63)**.

In comparison, movie **duration and rating showed a relatively weak correlation (~0.13)**, suggesting that longer runtime alone does not strongly determine audience ratings.

---

## Skills Demonstrated

* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* Pandas Data Manipulation
* Feature Engineering
* GroupBy & Aggregation
* Statistical Analysis
* Correlation Analysis
* Data Visualization
* Business Problem Solving
* Insight Generation
* Data-Driven Decision Making

---

## Repository Structure

```text
IMDb-Movies-Data-Analysis/
│
├── Imdb_dataset_Analysis.ipynb
├── movies.csv
└── README.md
```

---

## Project Summary

Analyzed **19,808 IMDb movies spanning 114 years**, performing data cleaning, EDA, visualization, and **20+ business analyses** to uncover insights across ratings, genres, revenue, directors, actors, and audience engagement.

---

## Conclusion

This project demonstrates an end-to-end approach to transforming raw movie data into meaningful business insights using Python.

Analysis of **19,808 movies** revealed notable patterns, including a **~0.63 correlation between votes and revenue**, **~84% higher average revenue for sequel-proxy movies**, and significant differences in performance across genres, directors, actors, and release periods.

The project demonstrates practical proficiency in **data cleaning, EDA, visualization, statistical analysis, business problem solving, and insight generation**.
