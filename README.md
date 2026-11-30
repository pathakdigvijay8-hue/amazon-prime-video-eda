# Amazon Prime Video – Exploratory Data Analysis

## Google Colab Notebook

**[Click here to open the Amazon Prime Video EDA Notebook in Google Colab](https://colab.research.google.com/drive/1IFb01OiqTG4hCWgRKUO6lumKs9BxSri9?usp=sharing)**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1IFb01OiqTG4hCWgRKUO6lumKs9BxSri9?usp=sharing)

---

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Amazon Prime Video movies and TV shows dataset using Python.

The objective is to understand the content library and identify patterns related to content types, genres, release years, production countries, runtime, IMDb ratings, votes, and TMDB popularity.

## Business Objectives

- Analyze the distribution of movies and TV shows.
- Identify the most common genres.
- Examine content release trends over the years.
- Explore content distribution across production countries.
- Analyze IMDb ratings, votes, and TMDB popularity.
- Study relationships between content characteristics and ratings.
- Generate meaningful business insights through data analysis and visualization.

## Datasets

This project uses two datasets:

### 1. Titles Dataset

- Title name
- Content type
- Description
- Release year
- Runtime
- Genres
- Production countries
- Age certification
- IMDb and TMDB ratings

### 2. Credits Dataset

- Person ID
- Name
- Character
- Role
- Associated title ID

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Project Workflow

1. Data Loading and Understanding
2. Data Cleaning and Preprocessing
3. Handling Missing Values and Duplicates
4. Exploratory Data Analysis
5. Data Visualization
6. Key Business Insights
7. Conclusion

## Exploratory Data Analysis

A total of 15 visualizations were created to explore different aspects of the dataset:

1. Distribution of Movies and TV Shows
2. Number of Titles Released per Year
3. Distribution of IMDb Ratings
4. Distribution of Age Certifications
5. Distribution of Movie and TV Show Runtime
6. Top 15 Genres on Amazon Prime Video
7. Top 15 Content-Producing Countries
8. Movies and TV Shows Released Over the Years
9. IMDb Ratings by Content Type
10. Relationship Between IMDb Votes and IMDb Ratings
11. Average IMDb Ratings by Genre
12. Average Runtime by Content Type
13. IMDb Ratings Over the Years
14. Correlation Between Ratings, Popularity and Release Year
15. Pair Plot of Numerical Variables

## Key Business Insights

- Movies dominate the content library, while TV shows represent a smaller share.
- Drama, Comedy, and Thriller are the most common genres.
- The United States contributes the highest number of titles, followed by India and the United Kingdom.
- TV shows have higher average IMDb ratings than movies in this dataset.
- Documentary titles show comparatively high average IMDb ratings.
- IMDb votes and TMDB popularity have a positive relationship.
- Content releases reached their highest point in 2021, followed by a noticeable decline in 2022.

## Conclusion

This project demonstrates how Exploratory Data Analysis using Python can help identify patterns and generate meaningful insights from a streaming platform's content dataset.

It also improved my practical understanding of data cleaning, data preprocessing, statistical analysis, and data visualization.

## Repository Structure

```text
amazon-prime-video-eda/
├── data/
│   ├── titles.csv
│   └── credits.csv
├── notebooks/
│   └── amazon_primevideo_movies_and_tvshows.ipynb
└── README.md
```

*Note: The repository structure assumes both CSV files are uploaded inside the `data/` folder.*

## Author

**Digvijay Pathak**

GitHub: [pathakdigvijay8-hue](https://github.com/pathakdigvijay8-hue)
