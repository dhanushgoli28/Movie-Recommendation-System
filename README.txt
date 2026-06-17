# Movie Recommendation System

## Project Overview

The Movie Recommendation System is a Machine Learning project that suggests movies to users based on the similarity of movie genres and descriptions. The system uses Content-Based Filtering to analyze movie features and recommend similar movies.

This project helps users discover movies that match their interests by comparing movie content such as genres and overviews.

---

## Features

* Recommends movies based on user input.
* Uses Content-Based Filtering technique.
* Calculates similarity between movies using Cosine Similarity.
* Simple and easy-to-use console-based application.
* Handles invalid movie names gracefully.

---

## Technologies Used

* Python
* Pandas
* Scikit-learn
* CountVectorizer
* Cosine Similarity

---

## Dataset

The dataset contains the following columns:

* Title
* Genres
* Overview

Example:

| Title   | Genres                   | Overview                       |
| ------- | ------------------------ | ------------------------------ |
| Avatar  | Action Adventure Fantasy | A marine on an alien planet... |
| Titanic | Romance Drama            | A love story aboard a ship...  |

---

## Working Principle

### 1. Data Preprocessing

* Load movie dataset.
* Select useful columns (title, genres, overview).
* Remove missing values.
* Combine genres and overview into a single feature called tags.

### 2. Feature Extraction

* Convert text data into numerical vectors using CountVectorizer.
* Remove common English stop words.

### 3. Similarity Calculation

* Compute Cosine Similarity between all movie vectors.
* Generate a similarity matrix.

### 4. Recommendation Generation

* User enters a movie name.
* System finds the selected movie.
* Retrieves the most similar movies.
* Displays the top 5 recommendations.

---

## Project Structure

Movie Recommendation System

├── app.py

├── movie.csv

└── README.md

---

## Installation

Install the required libraries:

```bash
pip install pandas scikit-learn
```

---

## Running the Project

Execute the program using:

```bash
python app.py
```

Enter a movie name when prompted:

```text
Enter movie name: Avatar
```

Example Output:

```text
Recommended Movies:

Guardians of the Galaxy
John Carter
Star Trek
The Avengers
Interstellar
```

---

## Machine Learning Technique Used

### Content-Based Filtering

Content-Based Filtering recommends items that are similar to a user's selected item based on its attributes.

In this project:

* Genres and movie overviews are used as features.
* CountVectorizer converts text into numerical form.
* Cosine Similarity measures similarity between movies.
* Movies with the highest similarity scores are recommended.

---

## Future Enhancements

* Build a Streamlit web interface.
* Add movie posters and ratings.
* Implement Collaborative Filtering.
* Use larger datasets such as MovieLens.
* Deploy the application online.

---

## Conclusion

This Movie Recommendation System demonstrates the application of Machine Learning techniques for personalized recommendations. By utilizing Content-Based Filtering and Cosine Similarity, the system efficiently recommends movies similar to a user's preferred movie.