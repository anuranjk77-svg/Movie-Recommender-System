# Content-Based Movie Recommendation Engine

A recommender system that suggests similar movies based on their content — plot, genre, keywords, cast, and director — using a bag-of-words vectorization approach and cosine similarity.

## Overview

This notebook builds a **content-based filtering** recommendation system on the TMDB 5000 Movie Dataset. Rather than relying on user ratings, it recommends movies by comparing textual "tags" describing each movie's content.

## Workflow

1. **Data Loading & Merging** – Loads `tmdb_5000_movies.csv` and `tmdb_5000_credits.csv`, merging them on movie title.
2. **Feature Selection** – Keeps `movie_id`, `title`, `overview`, `genres`, `keywords`, `cast`, and `crew`; drops rows with missing values.
3. **Feature Engineering** –
   - Parses stringified JSON/list fields (genres, keywords, cast, crew) using `ast.literal_eval`
   - Extracts the top 3 billed actors and the director's name
   - Strips spaces from multi-word names/tags to keep them as single tokens (e.g., "Sam Worthington" → "SamWorthington")
   - Combines overview + genres + keywords + cast + crew into a single `tags` column
