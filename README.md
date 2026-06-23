# Netflix Content Analysis Dashboard | Power BI

## Overview

This project presents an interactive Netflix Content Analysis Dashboard built using Power BI. The dashboard provides insights into Netflix's content library by analyzing Movies, TV Shows, Ratings, Genres, Countries, Release Trends, and Duration Types.

The objective is to transform raw Netflix data into meaningful business insights through interactive visualizations and KPI metrics.

---

## Dataset

Source: Kaggle – Netflix Movies and TV Shows Dataset

Dataset contains information about:

* Movies and TV Shows
* Ratings
* Countries
* Release Years
* Duration
* Genres
* Cast and Directors

Total Records: 8,807+

---

## Data Cleaning & Transformation

The dataset was cleaned and transformed using Power Query.

### Steps Performed

* Handled missing values in Director, Cast, and Country columns.
* Converted data types appropriately.
* Extracted Month and Day information from Date Added.
* Created Duration Value and Duration Type columns.
* Standardized categorical values for reporting.
* Prepared data for visualization and DAX calculations.

---

## DAX Measures Created

### Total Shows

Calculates total Netflix titles.

### Total Movies

Calculates total Movies available on Netflix.

### Total TV Shows

Calculates total TV Shows available on Netflix.

---

## Dashboard Components

### KPI Cards

* Total Shows: 9K
* Movies: 6K
* TV Shows: 3K

### Movie vs TV Show Distribution

Pie chart displaying the percentage share of Movies and TV Shows.

### Weekly Content Analysis

Bar chart showing the number of shows added across different days of the week.

### Ratings Analysis

Column chart displaying content distribution across ratings such as:

* TV-MA
* TV-14
* TV-PG
* R
* PG-13

### Country-wise Analysis

Interactive world map showing content availability across countries.

### Genre Analysis

Visualization displaying content count by genre.

### Monthly Trend Analysis

Line chart showing monthly content distribution and trends.

### Duration Type Analysis

Donut chart comparing:

* Movies (Minutes)
* TV Shows (Seasons)

### Interactive Filters

* Title Filter
* Release Year Range Selector

---

## Key Insights

* Movies account for approximately 70% of Netflix content.
* TV Shows contribute nearly 30% of the content library.
* TV-MA is the most common content rating.
* Netflix content is distributed across multiple countries worldwide.
* Monthly content additions remain relatively consistent throughout the year.
* Movie-based content dominates the platform compared to multi-season TV shows.

---

## Tools & Technologies

* Power BI
* Power Query
* DAX
* Microsoft Bing Maps
* Kaggle Dataset

---

## Dashboard Preview
<img width="1326" height="738" alt="image" src="https://github.com/user-attachments/assets/582769fc-3335-4cc9-9d96-53033f19bc2c" />


## Author

Tanashree Koshti

Aspiring Data Analyst | Power BI | SQL | Python | Data Visualization
