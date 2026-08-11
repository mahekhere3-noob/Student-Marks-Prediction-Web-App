# 📘 Student Marks Prediction Web App

## 📌 Overview

This project is an interactive Machine Learning web application built with Streamlit. It uses a Linear Regression model to predict a student's expected exam marks based on the number of hours they study.

The application provides a simple interface where users can enter their study hours and receive a predicted mark along with a visual representation of the model's prediction.

## ✨ Features

- Interactive Streamlit web interface
- Student marks prediction
- Linear Regression model
- Study hours input slider
- Predicted marks display
- Mean Absolute Error (MAE)
- Study Hours vs. Marks visualization
- Model prediction visualization
- Custom dark-themed dashboard

## 🤖 Machine Learning Model

The project uses **Linear Regression** to learn the relationship between study hours and exam marks.

The dataset contains study hours ranging from 2 to 10 hours and corresponding marks from 35 to 95. :contentReference[oaicite:1]{index=1}

The data is divided into training and testing sets, and the Linear Regression model is trained using the training data. :contentReference[oaicite:2]{index=2}

## 📊 Input

The main input feature is:

- **Hours Studied**

The application allows users to select between 0 and 12 study hours.

## 📈 Model Evaluation

The model is evaluated using **Mean Absolute Error (MAE)**.

MAE represents the average difference between the predicted marks and the actual marks on the test data. :contentReference[oaicite:3]{index=3}

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- Scikit-learn
- Matplotlib
- Linear Regression

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd Student-Marks-Prediction-Web-App
```

### 2. Install dependencies

```bash
pip install streamlit pandas scikit-learn matplotlib
```

### 3. Run the Streamlit application

```bash
streamlit run app.py
```

> Do not use `python app.py`. Streamlit applications should be launched using `streamlit run`. :contentReference[oaicite:4]{index=4}

## 📂 Project Structure

```text
Student-Marks-Prediction-Web-App/
│
├── app.py
├── student_marks_prediction.py
└── README.md
```

## 📊 Output

The application displays:

- Predicted exam marks
- Model's average prediction error
- Scatter plot of study hours and marks
- Linear Regression model fit
- User's predicted position on the graph

## 🔮 Future Improvements

- Add more student-related features such as attendance and previous marks
- Use a larger real-world dataset
- Compare multiple Machine Learning algorithms
- Add student performance categories
- Deploy the application online

## 📜 License

This project is for learning and educational purposes.
