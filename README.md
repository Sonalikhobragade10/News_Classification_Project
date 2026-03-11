# News_Classification_Project
This project builds a machine learning pipeline that classifies news articles into categories such as Business, Politics, Sports, and Technology.   The project is implemented using Python scripts and follows a structured ML workflow including preprocessing, feature engineering, model training, and evaluation.
## 📂 Dataset Source
Dataset used: BBC News Dataset

The dataset contains labeled news articles categorized into different topics such as:
- Business
- Politics
- Sports
- Technology
- Entertainment

Dataset Source:
https://www.kaggle.com/datasets/yufengdev/bbc-news

---

## 🏗 Project Folder Structure
news_classification_project/

data/
├── raw/
└── processed/

src/
├── data_preprocessing.py
├── feature_engineering.py
├── train.py
├── evaluate.py
└── config.py

models/
└── news_classifier.pkl

results/
└── metrics.txt

requirements.txt
README.md
main.py


---

## ⚙️ Machine Learning Pipeline

The project follows these steps:

1. **Data Preprocessing**
   - Load dataset
   - Handle missing values
   - Clean text (lowercase, remove punctuation)

2. **Feature Engineering**
   - Convert text to numerical features using **TF-IDF**

3. **Model Training**
   - Train a classification model using **Logistic Regression**

4. **Model Evaluation**
   - Evaluate performance using:
     - Accuracy
     - Confusion Matrix

5. **Pipeline Execution**
   - Entire pipeline runs from terminal using `main.py`

---

## 🚀 Steps to Run the Project

### 1 Install Dependencies


pip install -r requirements.txt


### 2 Run the Pipeline


python main.py


This will automatically execute:
- Data preprocessing
- Feature engineering
- Model training
- Model evaluation

---

## 🤖 Model Used

Logistic Regression

Reason:
- Works well for text classification
- Fast training
- High accuracy with TF-IDF features

---

## 📊 Final Results

Model Accuracy: **~90% 
## 📚 Key Learnings

- Implemented a complete Machine Learning pipeline
- Learned text preprocessing techniques
- Applied TF-IDF for feature extraction
- Trained and evaluated a classification model
- Structured a runnable ML project without using notebooks
## 👩‍💻 Author

Sonali Khobragade
