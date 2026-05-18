# Music Preference Prediction & Recommendation System

## Project Overview
This project predicts song popularity using machine learning and builds a recommendation system using Spotify audio features. The project includes data cleaning, exploratory data analysis (EDA), visualization, popularity prediction, and music recommendation techniques.

---

## Objectives
- Predict music popularity using machine learning
- Analyze relationships between song features
- Build a recommendation system for similar songs
- Visualize trends and patterns in music data

---

## Dataset
Dataset Source:

- Spotify Tracks Dataset from Kaggle

Dataset includes features such as:
- Danceability
- Energy
- Loudness
- Speechiness
- Acousticness
- Instrumentalness
- Valence
- Tempo
- Popularity

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data Analysis |
| NumPy | Numerical Operations |
| Matplotlib | Visualization |
| Seaborn | Data Visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development Environment |

---

## Machine Learning Models
- Random Forest Regressor
- Content-Based Recommendation System
- Cosine Similarity

---

## Exploratory Data Analysis
Performed various visualizations including:
- Correlation Heatmap
- Popularity Distribution
- Energy vs Popularity
- Danceability Analysis
- Feature Importance
- Song Clustering
- Recommendation Similarity Matrix

---

## Recommendation System
Built a content-based recommendation system using cosine similarity to recommend songs with similar audio features.

---

## Key Insights
- Danceability and energy significantly influence song popularity
- High acousticness songs tend to have niche audiences
- Similarity-based recommendation improves engagement

---

## Project Structure

```text
Music-Preference-Prediction/
│
├── dataset/
│   └── spotify.csv
│
├── notebook/
│   └── music_prediction.ipynb
│
├── visuals/
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Installation

Install required libraries:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

---

## Future Improvements
- Streamlit Web App Deployment
- Spotify API Integration
- Deep Learning Recommendation Engine
- Real-time Music Recommendation

---

## Author
Developed using Python and Machine Learning for Data Analytics and Recommendation System practice.
