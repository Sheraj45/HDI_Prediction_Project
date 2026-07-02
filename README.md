# 🌍 Human Development Index (HDI) Predictor

<p align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Flask](https://img.shields.io/badge/Flask-Web%20Framework-black?style=for-the-badge&logo=flask)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?style=for-the-badge&logo=scikitlearn)
![License](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</p>

---

## 📌 Project Overview

The **Human Development Index (HDI) Predictor** is a Machine Learning web application that predicts the **Human Development Index (HDI)** of a country using four key socioeconomic indicators.

The project uses a **Linear Regression** model trained on official Human Development data and deploys it using the **Flask** web framework.

---

## 🎯 Objectives

- Predict the Human Development Index (HDI)
- Build an end-to-end Machine Learning pipeline
- Deploy the trained model using Flask
- Provide a simple and user-friendly web interface
- Demonstrate practical Machine Learning skills

---

# 🧠 Machine Learning Workflow

```
Dataset Collection
        │
        ▼
Data Cleaning
        │
        ▼
Data Visualization
        │
        ▼
Data Preprocessing
        │
        ▼
Train-Test Split
        │
        ▼
Linear Regression Model
        │
        ▼
Model Evaluation
        │
        ▼
Pickle Serialization
        │
        ▼
Flask Web Application
        │
        ▼
HDI Prediction
```

---

# ✨ Features

- 🌍 Predicts HDI using Machine Learning
- 📊 Data Visualization
- 🧹 Data Cleaning & Preprocessing
- 📈 Linear Regression Model
- ⚡ Fast Predictions
- 💻 Interactive Flask Web Application
- 🎨 Modern User Interface

---

# 🛠 Tech Stack

| Technology   | Purpose               |
| ------------ | --------------------- |
| Python       | Programming Language  |
| Pandas       | Data Processing       |
| NumPy        | Numerical Computation |
| Matplotlib   | Visualization         |
| Seaborn      | Statistical Charts    |
| Scikit-Learn | Machine Learning      |
| Flask        | Web Framework         |
| HTML         | Frontend              |
| CSS          | Styling               |
| Pickle       | Model Serialization   |

---

# 📂 Project Structure

```
HDI_Prediction_Project
│
├── Dataset
│   └── HDI.csv
│
├── Flask
│   ├── app.py
│   ├── HDI.pkl
│   ├── templates
│   │     ├── index.html
│   │     └── result.html
│   └── static
│         ├── style.css
│         └── images
│
├── Training
│   └── HumDevIndex.ipynb
│
├── screenshots
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 📊 Dataset

The dataset contains Human Development indicators collected from the **United Nations Development Programme (UNDP)**.

### Features

- Country
- Life Expectancy
- Expected Years of Schooling
- Mean Years of Schooling
- Gross National Income (GNI) Per Capita

### Target

- Human Development Index (HDI)

---

# 🤖 Machine Learning Model

**Algorithm Used**

✔ Linear Regression

The model was trained using Scikit-Learn and evaluated on unseen test data.

---

# 📈 Model Performance

| Metric              | Score        |
| ------------------- | ------------ |
| R² Score            | **0.9760**   |
| Mean Absolute Error | **0.0161**   |
| Mean Squared Error  | **0.000485** |

The model achieved **97.6% prediction accuracy (R² Score)**, indicating excellent performance.

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/Sheraj45/HDI_Prediction_Project.git
```

Go to project directory

```bash
cd HDI_Prediction_Project
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run Flask

```bash
cd Flask
python app.py
```

Open

```
http://127.0.0.1:5000
```

---

# 📷 Screenshots

## 🏠 Home Page

![Home Page](screenshots/home.jpeg)

---

## 📝 Input Form

![Input](screenshots/input.jpeg)

---

## 📊 Prediction Result

![Prediction](screenshots/result.jpeg)

---

## 🔥 Correlation Heatmap

![Heatmap](screenshots/heatmap.png)

---

## 📈 Actual vs Predicted

![Graph](screenshots/prediction_graph.png)

---

# 📌 Future Enhancements

- Deploy on Render
- Add Multiple ML Models
- Improve UI
- Store Prediction History
- Compare Multiple Countries

---

# 👨‍💻 Author

## Mohammed Sheraj

**B.Tech - Computer Science and Engineering (Artificial Intelligence)**

Passionate about

- Artificial Intelligence
- Machine Learning
- Data Science
- Software Development

---

# ⭐ Acknowledgement

This project was developed as part of the **Artificial Intelligence & Machine Learning Virtual Internship**, applying Machine Learning concepts to build a real-world predictive web application using Flask.

---

## ⭐ If you like this project, consider giving it a Star!
