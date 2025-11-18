This repository contains two complete Machine Learning projects:
1️⃣ Spam Email Classifier
2️⃣ Weather Data Analysis & Temperature Prediction

Both projects demonstrate end-to-end machine learning workflows including data preprocessing, model development, evaluation, and predictions.

📂 Project Overview
1️⃣ Spam Email Classifier

A machine learning model designed to classify emails as Spam or Not Spam using classical NLP techniques and algorithms like Naive Bayes and SVM.

🔍 Features

Email text preprocessing (cleaning, tokenization, stopword removal)

TF-IDF vectorization

Multimodel training (Naive Bayes, SVM, Logistic Regression)

Evaluation metrics: Accuracy, Precision, Recall, F1-score

Interactive prediction script

🧠 Algorithms Used

Multinomial Naive Bayes

Support Vector Machine (SVM)

Logistic Regression

🛠 Tech Stack

Python, Scikit-learn

Pandas, NumPy

NLTK

Matplotlib / Seaborn

📁 Folder Structure
/Spam-Email-Classifier
│── data/
│── train.py
│── predict.py
│── model.pkl
│── README.md (this file includes both projects together)
│── requirements.txt

▶️ Running the Project
pip install -r requirements.txt
python train.py
python predict.py

2️⃣ Weather Data Analysis & Temperature Prediction

A predictive model that analyzes historical weather patterns and forecasts future temperature trends using regression and time-series techniques.

🔍 Features

Exploratory data analysis (EDA)

Trend and correlation visualizations

Regression-based temperature prediction

Optional ARIMA/SARIMA model for time series forecasting

Clean prediction scripts

🧠 Algorithms Used

Linear Regression

Random Forest Regressor

ARIMA / SARIMA (optional)

🛠 Tech Stack

Python

Pandas, NumPy

Scikit-learn

Matplotlib / Seaborn

📁 Folder Structure
/Weather-Prediction
│── data/
│── analysis.py
│── predict_temperature.py
│── model.pkl
│── README.md (combined)
│── requirements.txt

▶️ Running the Project
pip install -r requirements.txt
python analysis.py
python predict_temperature.py

🧩 Combined Repository Structure
ML-Projects/
│── Spam-Email-Classifier/
│── Weather-Prediction/
│── LICENSE
│── README.md

📦 Dependencies

You can use a single shared requirements.txt:

numpy
pandas
scikit-learn
nltk
matplotlib
seaborn
statsmodels

📈 Example Outputs
📧 Spam Classifier

Confusion matrix

TF-IDF vocabulary

Accuracy: ~96–98% depending on model

🌦 Weather Prediction

Temperature trend charts

Model RMSE/MAE

Future temperature predictions

👨‍💻 Author

BHUMIT RAVAL
