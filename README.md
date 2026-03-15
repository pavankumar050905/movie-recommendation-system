#  Movie Recommendation System

A Machine Learning based Movie Recommendation System built using Python and Streamlit.

---

##  Project Overview

This project recommends movies based on similarity between movie descriptions.  
The system uses Natural Language Processing techniques to analyze movie data and suggest similar movies.

When a user selects a movie, the system finds other movies with similar descriptions and recommends them.

---

##  Technologies Used

- Python
- Pandas
- Scikit-learn
- Streamlit
- TF-IDF Vectorization
- Cosine Similarity

---

##  How the System Works

1. Load movie dataset from Kaggle  
2. Clean and preprocess movie data  
3. Convert movie descriptions into vectors using **TF-IDF**  
4. Calculate similarity between movies using **cosine similarity**  
5. Display recommended movies through a **Streamlit web interface**

---

##  Project Structure

movie-recommender  
│  
├── app.py  
├── movies.pkl  
├── movie_recommendation_project_report.docx  
├── README.md  

---

##  Run the Project

###  Install dependencies

pip install streamlit pandas scikit-learn

###  Run the application

streamlit run app.py

The application will open in your browser at:

http://localhost:8501

---

##  Features

- Content-based movie recommendation  
- Interactive Streamlit web interface  
- Fast recommendation generation  
- Easy to run locally  

---

##  Dataset

Dataset used: **Kaggle Movie Metadata Dataset**

The dataset contains movie titles, descriptions, and genres.

---

##  Future Improvements

Possible enhancements:

- Add movie posters  
- Deploy the application online  
- Add collaborative filtering  
- Improve UI design  

---

## Author

**Pavan Kumar**

Software Engineering Student  
Interested in Full-Stack Development and Machine Learning

---

⭐ If you like this project, consider giving it a star!
