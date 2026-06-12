# 🎬 Movie Recommender System

A Content-Based Movie Recommendation System built using Python, Pandas, Scikit-learn, and Streamlit.

The system recommends movies similar to a selected movie by analyzing movie metadata such as genres, keywords, cast, crew, and overview. Recommendations are generated using Count Vectorization and Cosine Similarity.

## Features

* Content-based movie recommendations
* Interactive Streamlit web interface
* Movie similarity computation using NLP techniques
* TMDB 5000 Movies Dataset integration
* Top 5 similar movie recommendations

## Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* Streamlit
* NLTK

## Dataset

TMDB 5000 Movies Dataset

Files used:

* tmdb_5000_movies.csv
* tmdb_5000_credits.csv

## Machine Learning Pipeline

1. Data Cleaning and Preprocessing
2. Feature Extraction
3. Tag Generation using:

   * Overview
   * Genres
   * Keywords
   * Cast
   * Crew
4. Text Vectorization using CountVectorizer
5. Similarity Calculation using Cosine Similarity
6. Recommendation Generation

## Project Structure

movie-recommender-system/

├── app.py

├── Movie_Recommender_system.ipynb

├── movie_list.pkl

├── tmdb_5000_movies.csv

├── tmdb_5000_credits.csv

├── requirements.txt

└── README.md

## Installation

```bash
git clone https://github.com/your-username/movie-recommender-system.git

cd movie-recommender-system

pip install -r requirements.txt

streamlit run app.py
```

## Note

The generated similarity matrix file (`similarity.pkl`) is not included in this repository due to GitHub file size limitations. It can be regenerated using the notebook.

## Future Improvements

* Real-time TMDB poster integration
* Hybrid recommendation system
* User-based collaborative filtering
* Model optimization for deployment

## Author

Arjun Pathak

Computer Science Student | Machine Learning Enthusiast
