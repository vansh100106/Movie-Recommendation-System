🎬 Movie Recommendation System

A machine learning-based web application that recommends similar movies using TF-IDF and genre-based filtering.

🚀 Features

* Search movies by title.
* Browse trending, popular, and top-rated movies.
* View movie details, posters, and genres.
* Get similar movie recommendations.
* Interactive web interface.

🛠️ Technologies Used

* Python
* Streamlit
* FastAPI
* Pandas, NumPy, Scikit-learn
* TMDB API

⚙️ Installation

pip install -r requirements.txt
uvicorn main:app --reload
streamlit run app.py

🧠 Recommendation Algorithm

* TF-IDF: Finds similar movies using cosine similarity.
* Genre-Based Filtering: Recommends movies from the same genre.

🎯 Objective

To help users discover movies based on their interests using machine learning and movie metadata.

👨‍💻 Author

Vansh

📄 License

This project is intended for educational and learning purposes. Review the relevant dataset and TMDB API terms before redistributing or deploying the application.
