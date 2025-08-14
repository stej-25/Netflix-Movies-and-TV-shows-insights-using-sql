# Netflix Movies and TV Shows – Advanced SQL Analysis

## 📌 Overview
This project analyzes the **Netflix Movies and TV Shows dataset** (~8,800 titles) using **MySQL**.  
It answers **15 real-world business questions** about content trends, ratings, genres, countries, and key contributors in the Netflix catalog.  
The analysis uses **SQL queries** with string manipulation, filtering, aggregation, and window functions.

---

## 📂 Dataset
**Source:** [Netflix Titles Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows)  
**Rows:** ~8,800  
**Columns:** 12  
Key fields:
- `type` – Movie or TV Show
- `title` – Title name
- `director` – Director(s) name
- `casts` – Cast members
- `country` – Production country
- `date_added` – Date added to Netflix
- `release_year` – Release year
- `rating` – Content rating (e.g., PG, TV-MA)
- `duration` – Duration in minutes or seasons
- `listed_in` – Genres
- `description` – Short description

---

## 🎯 Business Problems Solved

1. **Count the number of Movies vs TV Shows**  
2. **Find the most common rating** for Movies and TV Shows separately  
3. **List all movies released in a specific year** (e.g., 2020)  
4. **Top 5 countries** with the most content  
5. **Find the longest movie** by duration  
6. **List content added in the last 5 years**  
7. **List all content by a specific director** (e.g., Rajiv Chilaka)  
8. **Find all TV Shows with more than 5 seasons**  
9. **Count the number of content items in each genre**  
10. **Top 5 years** with the highest average content release in India  
11. **List all movies that are Documentaries**  
12. **Find all content without a director**  
13. **List all movies featuring Salman Khan** in the last 10 years  
14. **Top 10 actors** with most appearances in Indian movies  
15. **Categorize content as 'Good' or 'Bad'** based on keywords (`kill`, `violence`)

---

## 🛠️ Technologies Used
- **MySQL** – Data storage & analysis  
- **SQL** – Advanced queries for trend analysis and aggregation  
- **MySQL Workbench** – Query execution and visualization

---

## 📊 Key Insights
- Movies make up **~69%** of total Netflix content, TV Shows ~31%.
- **TV-MA** is the most common rating for TV Shows, while **TV-14** dominates Movies.
- The **United States, India, UK, Canada, and Japan** are top content-producing countries.
- The **longest movie** is *Black Mirror: Bandersnatch* (312 minutes).
- India’s peak release year contributed **~9.5%** of all Netflix content that year.
- **94%** of titles are categorized as “Good” based on description keywords.

---

## 📥 How to Run
1. Enable `LOCAL INFILE` in MySQL:
   - In MySQL Workbench → Manage Connections → Advanced → Add `OPT_LOCAL_INFILE=1`
2. Run:
   ```sql
   SET GLOBAL local_infile = 1;
