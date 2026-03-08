# 🎬 Movie Recommendation System

A personalized movie recommendation system built with Python that combines **Collaborative Filtering (SVD)** and **Mood-Based Filtering** to suggest movies based on how you feel.

> **Authors:** Talha Hanif (22P-9051) · Azhan Shoaib (22P-9054) · Muhammad Subhan Tariq (22P-9067)  
> **Course:** Artificial Intelligence — FAST NUCES Peshawar

---

## 📌 Features

- 🎭 **Mood-Based Filtering** — Recommend movies based on your current mood (happy, sad, excited, relaxed, angry, romantic, scared)
- 🤝 **Collaborative Filtering** — Uses SVD (Singular Value Decomposition) via the `Surprise` library
- 🎬 **Genre & Year Filters** — Optionally narrow results by genre and release year range
- 📊 **Visualizations** — Generates bar charts (estimated ratings) and pie charts (genre distribution)
- 🏷️ **Top Tags** — Shows the most common tags for recommended movies

---

## 🗂️ Project Structure

```
movie-recommender/
├── data/
│   ├── movies.csv
│   ├── ratings.csv
│   └── tags.csv
├── movie_recommender.py
├── movie_recommender.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/movie-recommender.git
cd movie-recommender
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Download the dataset**

Download the [MovieLens Small Latest Dataset](https://www.kaggle.com/datasets/shubhammehta21/movie-lens-small-latest-dataset) from Kaggle and place the three CSV files inside the `data/` folder:
```
data/movies.csv
data/ratings.csv
data/tags.csv
```

---

## ▶️ How to Run

```bash
python movie_recommender.py
```

You will be prompted to enter:
| Input | Example |
|---|---|
| Mood | `happy` |
| Genre (optional) | `Comedy` |
| Start Year (optional) | `2000` |
| End Year (optional) | `2020` |

---

## 💡 Example Output

```
Enter your current mood: sad
Enter a preferred genre: Action
Enter start year: 2000
Enter end year: 2020

Recommendations for mood: sad
  - Logan (2017) (Action|Sci-Fi) [2017] | Estimated Rating: 4.74
  - Léon: The Professional (1994) (Action|Crime|Drama) [1994] | Estimated Rating: 4.67
  - Lord of War (2005) (Action|Crime|Drama) [2005] | Estimated Rating: 4.27

Top 5 Tags for These Movies:
  - dark: 2 occurrences
  - emotional: 2 occurrences
  - visually stunning: 2 occurrences
```

**Bar Chart:**

![Recommendations Bar Chart](outputs/recommendation_ratings.png)

**Pie Chart:**

![Genre Distribution](outputs/genre_distribution.png)

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical operations |
| `scikit-surprise` | SVD collaborative filtering |
| `matplotlib` | Visualizations |

---

## 📚 Dataset

[MovieLens Small Latest Dataset](https://grouplens.org/datasets/movielens/latest/) by GroupLens Research — contains 100,836 ratings and 3,683 tags across 9,742 movies.

---

## 🔮 Future Improvements

- Dynamic tag generation using NLP
- Web-based UI using Flask or Streamlit
- Support for multiple users
- Real-time rating updates

---

## 📄 License

This project is for educational purposes as part of an AI course at FAST NUCES Peshawar.
