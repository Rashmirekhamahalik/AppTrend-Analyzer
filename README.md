# 📊 App Insights Analyzer

A comprehensive **Exploratory Data Analysis (EDA)** project that analyzes the **Google Play Store Apps dataset** to uncover insights about app ratings, installs, categories, and pricing trends using Python data analysis libraries.

---

## 🚀 Project Overview

**App Insights Analyzer** explores the Google Play Store dataset to understand patterns and trends in mobile applications.

The project focuses on transforming raw data into meaningful insights through **data cleaning, analysis, and visualization**.

This analysis helps answer questions such as:

* Which app categories dominate the Play Store?
* What factors influence app popularity?
* Do higher ratings lead to more installs?
* How do free apps compare with paid apps?

---

## 🎯 Project Objectives

The main objectives of this project are:

* Perform **data cleaning and preprocessing**
* Conduct **Exploratory Data Analysis (EDA)**
* Analyze **app ratings and reviews**
* Compare **free vs paid apps**
* Identify **trends in installs**
* Visualize insights using charts and graphs

---

## 🛠️ Tech Stack

| Technology       | Purpose                        |
| ---------------- | ------------------------------ |
| Python           | Programming Language           |
| Pandas           | Data manipulation and analysis |
| NumPy            | Numerical computations         |
| Matplotlib       | Data visualization             |
| Seaborn          | Statistical visualization      |
| Jupyter Notebook | Interactive data analysis      |

---

## 📂 Project Structure

```
App-Insights-Analyzer/
│
├── dataset/
│   └── googleplaystore.csv
│
├── notebooks/
│   └── playstore_eda.ipynb
│
├── images/
│   └── visualizations.png
│
├── requirements.txt
│
└── README.md
```

---

## 📊 Dataset Information

The dataset contains information about **Google Play Store applications**, including:

* App Name
* Category
* Rating
* Reviews
* Size
* Installs
* Type (Free/Paid)
* Price
* Content Rating
* Genres
* Last Updated

---

## 🔍 Project Workflow

### 1️⃣ Data Loading

Load the dataset using **Pandas**.

```python
import pandas as pd

df = pd.read_csv("googleplaystore.csv")
df.head()
```

---

### 2️⃣ Data Cleaning

The dataset contains missing values, duplicates, and inconsistent formats.
Data cleaning steps performed include:

* Removing duplicate records
* Handling missing values
* Converting columns to correct data types
* Cleaning installs and price columns

Example:

```python
df.drop_duplicates(inplace=True)
df.dropna(inplace=True)
```

---

### 3️⃣ Exploratory Data Analysis

EDA was performed to discover patterns and insights in the dataset.

Key analysis performed:

* Category distribution
* Ratings distribution
* Install trends
* Price distribution
* Free vs Paid apps comparison

---

## 📈 Example Visualization

```python
import seaborn as sns
import matplotlib.pyplot as plt

plt.figure(figsize=(10,6))
sns.countplot(x='Category', data=df)
plt.xticks(rotation=90)
plt.title("App Category Distribution")
plt.show()
```

---

## 🔑 Key Insights

Some important insights discovered during the analysis:

* **Free apps dominate the Play Store**
* **Game category has the highest number of apps**
* Apps with **higher reviews tend to have higher installs**
* Most apps have ratings between **4.0 and 4.5**
* Paid apps represent a **small percentage of total apps**

---

## ▶️ How to Run the Project

### 1️⃣ Clone the repository

```
git clone https://github.com/yourusername/app-insights-analyzer.git
```

### 2️⃣ Navigate to project directory

```
cd app-insights-analyzer
```

### 3️⃣ Install required libraries

```
pip install -r requirements.txt
```

### 4️⃣ Launch Jupyter Notebook

```
jupyter notebook
```

Open the notebook file and run all cells.

---

## 📷 Sample Visualizations

This project generates multiple charts including:

* App Category Distribution
* Rating Distribution
* Installs Analysis
* Price Distribution
* Free vs Paid Apps Comparison

---

## 💡 Future Improvements

Possible improvements for this project include:

* Building a **Machine Learning model to predict app ratings**
* Creating an **interactive dashboard using Streamlit**
* Performing **sentiment analysis on app reviews**
* Deploying the project as a **web application**

---

## 🤝 Contributing

Contributions are welcome!

Steps to contribute:

1. Fork the repository
2. Create a new branch
3. Make your changes
4. Commit the changes
5. Open a Pull Request

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👩‍💻 Author

**Rashmirekha Mahalik**

 **Python Developer | Data Analyst**

---

⭐ If you found this project useful, please **star the repository**!
