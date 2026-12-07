# Movie Recommendation System

A notebook that recommends five similar titles from the TMDB 5000 dataset. It builds tags from movie metadata, vectorizes them with TF-IDF, and ranks films by cosine similarity.

## Run an example

1. Open [ML_Project (1).ipynb](ML_Project%20%281%29.ipynb) in Colab or Jupyter.
2. Place `tmdb_5000_movies.csv` and `tmdb_5000_credits.csv` next to the notebook or update the two input paths.
3. Run the notebook cells, then try `recommend("Man of Steel")` or `recommend("The Dark Knight Rises")`.

Enter a title present in the dataset. Recommendations reflect the similarity of the metadata and are shared across users.
