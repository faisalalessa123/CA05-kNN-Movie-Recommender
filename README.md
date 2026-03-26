# CA05 – kNN Movie Recommender Engine

## Overview
This project develops a movie recommendation system using the k-Nearest Neighbors (kNN) algorithm to identify the five most similar movies to a given query movie, “The Post.” The goal is to simulate a basic content-based recommendation system similar to those used by streaming platforms.

The model recommends movies based on similarity in genre composition and IMDB rating, without relying on user behavior or preferences.

---

## Dataset

The dataset used in this project is a subset of IMDB movie data consisting of 30 movies.

Each movie is represented by:
- IMDB rating
- Binary indicators for genres:
  - Biography
  - Drama
  - Thriller
  - Comedy
  - Crime
  - Mystery
  - History

The dataset is intentionally simplified and does not include additional features such as actors, directors, or plot summaries. Similarity is determined strictly based on genre overlap and rating proximity.

The dataset is loaded directly from a GitHub source within the notebook.

---

## Methodology

1. Load and inspect the dataset to confirm structure and data quality.
2. Select relevant numerical features:
   - IMDB rating
   - Genre indicator variables
3. Remove non-essential columns such as movie identifiers.
4. Construct a feature matrix where each movie is represented in an 8-dimensional space.
5. Apply the k-Nearest Neighbors algorithm using scikit-learn’s NearestNeighbors.
6. Use Euclidean distance to measure similarity between movies.
7. Create a feature vector for the query movie “The Post.”
8. Identify the five nearest neighbors based on distance.

---

## Results

The model successfully identifies the five movies most similar to “The Post.”

- Recommendations are based on the smallest Euclidean distances.
- Output includes both movie names and similarity distances.
- A visualization is included to show relative similarity between recommended movies.

---

## Model Interpretation

kNN is a non-parametric, instance-based algorithm that does not learn a generalized model. Instead, it compares each movie directly to others in the dataset based on feature similarity.

In this implementation:
- Each movie is treated as a point in feature space.
- Similarity is determined using Euclidean distance.
- All features are weighted equally.

This approach is simple and effective for small datasets and intuitive recommendation tasks.

---

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Run all cells sequentially.
3. The dataset will load automatically from the provided online source.
4. Results and visualizations will be generated within the notebook.

Libraries used:
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn

---

## Limitations

- Small dataset (30 movies) limits generalization.
- No user preference or behavioral data included.
- Important features such as actors, directors, and plot are not considered.
- Euclidean distance assumes equal importance across all features.
- kNN does not scale well to very large datasets.

---

## Conclusion

This project demonstrates how a kNN-based recommendation system can be built using structured movie data. By leveraging genre information and IMDB ratings, the model successfully identifies similar movies to a given query.

While simplified, the implementation effectively illustrates how distance-based algorithms can be applied to recommendation systems.

---

## Authors

Faisal Alessa  
Jake Bonavia  

MSBA – Loyola Marymount University
