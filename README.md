# FilmPulse – Movie Review Sentiment Detection

FilmPulse is an interactive movie review sentiment analysis application developed using Machine Learning and Natural Language Processing (NLP).

It analyses movie reviews and classifies them into **Positive** and **Negative** sentiments using a Multinomial Naive Bayes classifier. The application also provides an interactive dashboard where users can explore movies, submit reviews, and understand audience opinions through visualisations.

## Why FilmPulse?

Every movie receives different opinions from its audience. However, manually analysing hundreds or thousands of reviews to understand the overall audience response can be time-consuming.

FilmPulse addresses this problem by automating sentiment classification and presenting audience opinions in an organised and interactive way.

The project demonstrates how Machine Learning and NLP can be applied to real-world review analysis.

## Features

- **Movie Exploration:** Browse a collection of movies and view their information.
- **Review Submission:** Allow users to submit their own movie reviews.
- **Sentiment Prediction:** Automatically classify reviews as Positive or Negative.
- **Audience Insights:** Analyse audience sentiment distributions and statistics.
- **Interactive Visualisations:** Understand review trends through interactive charts.
- **Model Performance:** Explore the evaluation results of the trained ML model.

## Machine Learning Approach

FilmPulse uses the following machine learning pipeline:

1. **Dataset:** IMDb Movie Review Dataset.
2. **Preprocessing:** Prepare review text and sentiment labels.
3. **Feature Extraction:** Convert text into numerical features using TF-IDF.
4. **Model Training:** Train a Multinomial Naive Bayes classifier.
5. **Evaluation:** Evaluate the model using accuracy and a confusion matrix.
6. **Integration:** Integrate the trained model into a Streamlit dashboard.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | Multinomial Naive Bayes |
| Feature Extraction | TF-IDF |
| Maximum Features | 50,000 |
| N-gram Range | (1, 2) |
| Minimum Document Frequency | 2 |
| Alpha | 0.5 |
| Training Reviews | 25,000 |
| Testing Reviews | 25,000 |

## Model Performance

The trained model achieved an accuracy of **87.24%** on the IMDb test dataset.

## Technologies Used

- Python
- Machine Learning
- Natural Language Processing (NLP)
- Scikit-learn
- TF-IDF
- Multinomial Naive Bayes
- Streamlit
- Pandas
- NumPy
- Plotly
- Joblib
- Google Colab


## Project Structure

```text
filmpulse/
│
├── filmpulse.py
└── README.md
```

## Dataset

The project uses the IMDb Movie Review Dataset containing:

- 25,000 training reviews.
- 25,000 testing reviews.
- Binary sentiment labels: Negative (0) and Positive (1).

Dataset: [IMDb Movie Review Dataset – Hugging Face](https://huggingface.co/datasets/stanfordnlp/imdb)

## Project Objective

FilmPulse was developed as a Machine Learning mini-project to demonstrate the practical application of NLP, text classification, model evaluation, and interactive data visualisation.

It combines a trained sentiment classification model with a user-friendly dashboard to make movie audience sentiment easier to understand.

## Future Improvements

- Expand the movie database.
- Explore advanced classification algorithms.
- Improve prediction performance using larger and more diverse datasets.
- Introduce additional sentiment categories.

---

**FilmPulse – Where every opinion shapes a movie's reputation.**


## Output Screenshots

![Screenshot 1](screenshots/Screenshot1.png)

![Screenshot 2](screenshots/Screenshot2.png)

![Screenshot 3](screenshots/Screenshot3.png)

![Screenshot 4](screenshots/Screenshot4.png)

![Screenshot 5](screenshots/Screenshot5.png)

![Screenshot 6](screenshots/Screenshot6.png)

![Screenshot 7](screenshots/Screenshot7.png)

![Screenshot 8](screenshots/Screenshot8.png)

![Screenshot 9](screenshots/Screenshot9.png)
