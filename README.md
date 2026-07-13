# Movie Recommender System

A content-based movie recommendation engine built using **Natural Language Processing (NLP)** and **Cosine Similarity**. This system analyzes movie metadata—including genres, keywords, cast, and crew—to recommend movies that are textually and contextually similar to a user's favorite film.

---

## Features
* **Content-Based Filtering**: Recommends items based on a comparison between the content of the items and a user profile.
* **Text Preprocessing**: Implements NLP techniques including tokenization, lowercasing, stemming/lemmatization, and stop-word removal.
* **Feature Extraction**: Uses `CountVectorizer` or `TF-IDF` to convert text metadata into numerical vectors.
* **Similarity Computation**: Utilizes **Cosine Similarity** to calculate the distance between movie vectors and identify top recommendations.

---

## Tech Stack & Libraries
* **Language**: Python
* **Environment**: Jupyter Notebook
* **Data Manipulation**: `pandas`, `numpy`
* **Natural Language Processing**: `nltk` or `spacy`
* **Machine Learning**: `scikit-learn` (specifically `CountVectorizer` and `cosine_similarity`)

---

## How It Works

1. **Data Cleaning & Merging**: Combines movie datasets (e.g., TMDB 5000 movies and credits dataset) into a cohesive dataframe.
2. **Feature Engineering**: Extracts relevant columns such as `genres`, `keywords`, `cast`, and `director`.
3. **Creating Tags**: Merges these features into a single unified text column string called `tags` for each movie.
4. **Vectorization**: Converts the text tags into a multi-dimensional vector space.
5. **Similarity Matching**: When a user inputs a movie title, the system finds its vector, computes the cosine similarity against all other movie vectors, and returns the top 5–10 closest matches.

---

## Getting Started

### Prerequisites
Ensure you have Python installed, then install the required dependencies:
```bash
pip install pandas numpy scikit-learn nltk
