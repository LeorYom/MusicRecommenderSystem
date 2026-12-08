# Music Recommendation System

**1st place out of 18 teams** in a Kaggle class competition at Stevens Institute of Technology (AAI-627).

For each of 20,000 users, the system ranks 6 candidate tracks and predicts the 3 that user will like, for 120,000 predictions in total. Predictions are based on each user's past ratings of tracks, albums, artists and genres.

Built by Leor Yomtobian and Yash Surve.

## Approach

The task is treated as binary classification: will this user like this track? For each user, the 3 tracks with the highest predicted probability are labeled 1 and the other 3 are labeled 0.

### Feature engineering

The winning random forest uses 11 features built from the rating history:

| Feature | What it captures |
| --- | --- |
| Artist score | The user's rating of the track's artist, capped at 100 |
| Genre score | The user's average rating of the track's genres |
| Weighted artist score | Artist score, counted only when the user actually rated the artist |
| Weighted genre score | Genre score, scaled by the share of the track's genres the user has rated |
| Album, artist and genre "missing" flags | Whether the user has rated the album, artist or any genre |
| Artist popularity | The artist's average rating across all users |
| User rating variance | How spread out the user's ratings are |
| User rating count | How many ratings the user has given (log-scaled and capped) |
| Genre count | How many genres the track belongs to |

Missing scores default to the user's own average rating rather than zero, so sparse users are not penalized.

### Cold start

- **Users with no rating history:** tracks are ranked by artist popularity across all users.
- **Near ties:** when the model's probabilities for a user's 6 tracks are within 0.03 of each other, tracks are ranked by the user's artist scores instead.

### Models

| Model | Tuning |
| --- | --- |
| **Random forest (winning submission)** | 50-iteration randomized search over tree count, depth, split and leaf sizes, and features per split; 5-fold cross-validation; balanced class weights |
| XGBoost | 15 features; 30-iteration randomized search over learning rate, depth, subsampling and class weighting; stratified 5-fold cross-validation |
| Logistic regression | Baseline on the same features |
| Decision tree | Grid search over tree depth and split sizes |

All models scale features with a robust scaler, which limits the effect of outliers.

## How to run

1. Place the course data files in the same folder as the notebook. They were provided by the course and are not included here:
   - `trainIdx2_matrix.txt`: user ratings (`user|item|score`)
   - `testTrack_hierarchy.txt`: candidate tracks with album, artist and genres (`user|track|album|artist|genre...`)
   - `test2_new.txt`: labeled user-track pairs (`user|track|label`)
2. Install the dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Run `music_recommender.ipynb`. Each section trains one model and writes its own submission CSV.

## Tools

Python, scikit-learn, XGBoost, NumPy

## Authors

Leor Yomtobian and Yash Surve
