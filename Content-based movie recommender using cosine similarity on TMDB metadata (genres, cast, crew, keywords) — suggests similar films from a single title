## 🧠 How It Works
1. Merge TMDB movies + credits datasets (5,000 movies)
2. Extract key features: `overview`, `genres`, `keywords`, top 3 `cast` members, `director`
3. Combine all features into a single "tags" string per movie
4. Vectorize tags using `CountVectorizer` (bag-of-words, 5000 features, English stop words removed)
5. Compute pairwise **cosine similarity** across all movies
6. For a given movie, return the 5 most similar titles by similarity score

**Similarity Heatmap (first 20 movies)**
![Similarity Heatmap](readme_assets/similarity_heatmap.png)

## 🛠️ Tech Stack
- Python, Pandas, NumPy
- Scikit-learn (`CountVectorizer`, `cosine_similarity`)
- Matplotlib, Seaborn

## 🚀 Run It
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook Content-Based_Movie_Recommendation_Engine.ipynb
```

```python
recommend('Avatar')  # returns top 5 similar movies
```

## 📁 Dataset
[TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) — `tmdb_5000_movies.csv` + `tmdb_5000_credits.csv`
