
# 🩺 Diabetes Prediction System

A machine learning web application that predicts whether a patient is **Diabetic or Not Diabetic** based on health parameters. Built with Python, Flask, and Scikit-learn.

---

## 📌 Features

- Accepts 8 patient health inputs via a clean web form
- Preprocesses data using an imputer and standard scaler
- Predicts diabetes risk using a trained **Random Forest** classifier
- Displays the result instantly on the same page
- Dark-themed, responsive UI

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.x |
| Web Framework | Flask |
| ML Library | Scikit-learn |
| Data Processing | NumPy, Pandas |
| Model | Random Forest Classifier |
| Frontend | HTML, CSS |

---

## 📂 Project Structure

```
DiabetesProject/
│
├── app.py               # Flask application & prediction logic
├── rf_model.pkl         # Trained Random Forest model
├── scaler.pkl           # StandardScaler for feature scaling
├── imputer.pkl          # Imputer for handling missing/zero values
│
└── templates/
    └── index.html       # Frontend web form
```

---

## ⚙️ How to Run Locally

### 1. Clone the repository
```
git clone https://github.com/HaripriyaDhanireddy/DiabetesProject.git
cd DiabetesProject
```

### 2. Install dependencies
```
pip install flask scikit-learn numpy pandas
```

### 3. Run the app
```
python app.py
```

### 4. Open in browser
```
http://127.0.0.1:5000
```

---

## 🧪 Input Features

| Feature | Description |
|---|---|
| Number of Pregnancies | How many times the patient has been pregnant |
| Glucose Concentration | Plasma glucose concentration |
| Diastolic Blood Pressure | Blood pressure (mm Hg) |
| Insulin | 2-Hour serum insulin (mu U/ml) |
| BMI | Body Mass Index |
| Diabetes Pedigree Function | Likelihood of diabetes based on family history |
| Age | Age of the patient |
| Skin Thickness | Triceps skin fold thickness (mm) |

---

## 🤖 ML Pipeline

1. **Data Preprocessing** — Zero values replaced using SimpleImputer
2. **Feature Scaling** — Normalized using StandardScaler
3. **Model Training** — Compared KNN, Naive Bayes, and Random Forest; Random Forest gave the best accuracy
4. **Deployment** — Served via Flask as a web application

---

## 📊 Dataset

- **Source:** Pima Indians Diabetes Dataset (Kaggle)
- **Records:** 768 patient records
- **Target:** Binary classification — Diabetic (1) / Not Diabetic (0)

---

## 👩‍💻 Author

**Dhanireddy Haripriya**
B.Tech in Computer Science & Engineering — RGUKT Ongole
📧 haripriya0356@gmail.com
🔗 LinkedIn | GitHub — https://github.com/HaripriyaDhanireddy
```

