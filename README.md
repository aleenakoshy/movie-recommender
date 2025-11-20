Movie Recommendation System (Content-Based)

This project is a content-based movie recommender system built with Python.  
It recommends movies based on genres similarity using TF-IDF vectorization and cosine similarity.



Dataset
- `5000movies.csv` (contains movie titles and genres)  
- Missing values in genres are handled in the code.


How to Run
1. Clone this repository.
2. Make sure `movies.csv` is in the same folder.
3. Open `movie_recommender.ipynb` in Jupyter Notebook.
4. Run the notebook step by step.
5. Use the function `recommend_movies("title", n=5)` to get movie recommendations.

Example Usage
recommend_movies("Toy Story (1995)", n=5)


Technologies Used

Python
Pandas
Scikit-learn (TfidfVectorizer, cosine_similarity
Jupyter Notebook


Features

Recommend movies based on genre similarity.

Handles missing genre data gracefully.

Clean and reusable function for recommendations.

