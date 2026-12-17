# What Should We Watch Together?

INST414 final project by Ishika Reddy and Kyra Hawes. It extends Ishika's Module 5 post, "Can a Model Learn My Movie Taste?", and uses the k-means clustering method from Module 3.

The notebook trains one random forest for each of us on our Letterboxd ratings. It tests whether a joint score containing Ishika's predicted probability × Kyra's finds films we both like better than TMDB crowd ratings do. It then ranks films that neither of us has seen to make a "watch together" list.

## Files
- `INST414 Final Project.ipynb`: all of the analysis
- `ishika_ratings.csv`, `ishika_watched.csv`: Ishika's Letterboxd ratings export, watched export
- `kyra_ratings.csv`, `kyra_watched.csv`: Kyra's Letterboxd ratings export, watched export
- `film_data.json`: TMDB data for Ishika's films (from Module 5)
- `fig1`–`fig6` PNGs: the figures in the post

## To reproduce
1. Get a free TMDB API key and add it in Colab under Secrets (key icon) with the name `TMDB_KEY`. It is not included in this repo.
2. `pip install pandas numpy scikit-learn matplotlib requests`
3. Upload the 4 CSVs and `film_data.json` to Colab, then run the notebook from top to bottom (about 10 minutes, mostly TMDB API calls).

The saved outputs in the notebook are from our original run. TMDB's "popular" list changes daily, so a rerun pulls a slightly different set of candidate films and the recommendation lists will differ a little. The model results and the main test use only our own rated films, so they should match closely.
