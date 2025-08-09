# 🎬 Movie Recommendation System

## 📌 Project Overview
This is a **Movie Recommendation System** built using collaborative filtering and content-based filtering techniques.  
It uses two datasets — `movies.csv` and `ratings.csv` — to recommend movies to users based on their preferences and past ratings.

The project demonstrates:
- Loading and preprocessing datasets
- Building a recommendation model
- Displaying top recommendations for a given user or movie

---

## 📂 Dataset
- **movies.csv** — Contains movie IDs, titles, and genres.
- **ratings.csv** — Contains user IDs, movie IDs, ratings, and timestamps.

You can download the datasets from:
https://files.grouplens.org/datasets/movielens/ml-25m.zip

Place both CSV files in the same directory as the notebook.

---

## 🛠 Tech Stack
- **Python 3.x**
- **Pandas** — Data manipulation
- **NumPy** — Numerical computations
- **Scikit-learn** — Model building (cosine similarity, TF-IDF, etc.)
- **Matplotlib** / **Seaborn** — Data visualization

---

## 📦 Installation
First, clone the repository:
```bash
git clone https://github.com/pranavpatil2316/Movie-Recommender_System.git
cd Movie-Recommender_System
````

Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

---

## ▶ How to Run

1. Make sure `movies.csv` and `ratings.csv` are in the project directory.
2. Open the notebook:

   ```bash
   jupyter notebook movie_recommendations.ipynb
   ```
3. Run all cells to:

   * Load datasets
   * Train the recommendation model
   * Generate recommendations

---

## 📊 Example Output

*(Replace the below with your actual output after running the notebook)*

**Example: Recommendations for Movie — "The Godfather (1972)"**

```
1. The Godfather: Part II (1974)
2. Goodfellas (1990)
3. Pulp Fiction (1994)
4. Scarface (1983)
5. Casino (1995)
```

**Example: Recommendations for User ID — 5**

```
1. The Dark Knight (2008)
2. Inception (2010)
3. Interstellar (2014)
4. Fight Club (1999)
5. The Matrix (1999)
```
