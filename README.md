# 📊 Exploratory Data Analysis (EDA) on Book Dataset

## 📌 Project Overview

This project was developed as part of the **CodeAlpha Data Analytics Internship**.

The objective of this project is to perform Exploratory Data Analysis (EDA) on a book dataset collected through web scraping. The analysis helps uncover patterns, trends, and insights related to book prices, ratings, and availability.

---

## 🎯 Objectives

- Understand the structure of the dataset.
- Clean and preprocess data.
- Perform statistical analysis.
- Visualize data using charts and graphs.
- Extract meaningful insights for decision-making.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 📂 Project Structure

CodeAlpha_EDA/

├── books_dataset.csv

├── eda.py

├── ratings_distribution.png

├── price_distribution.png

├── availability_distribution.png

├── README.md

└── screenshots/

---

## 📊 Dataset Information

The dataset contains information about books including:

- Title
- Price
- Availability
- Rating

Total Records: **1000 Books**

---

## 🔍 Analysis Performed

### 1. Data Exploration

- Dataset Shape
- Column Information
- Data Types
- Missing Value Analysis

### 2. Data Cleaning

- Removed currency symbols from Price column.
- Converted Price values into numerical format.

### 3. Statistical Analysis

- Total Books
- Average Price
- Highest Price
- Lowest Price
- Rating Distribution

### 4. Data Visualization

#### Book Ratings Distribution

Shows the frequency of different book ratings.

#### Book Price Distribution

Displays the distribution of book prices across the dataset.

#### Book Availability Distribution

Shows the availability status of books.

---

## 📈 Key Findings

### 📚 Rating Analysis

- One-star rated books are the most common category.
- Ratings are fairly distributed across all categories.

### 💰 Price Analysis

- Book prices range approximately from £10 to £60.
- Most books fall within the moderate price range.

### ✅ Availability Analysis

- All books in the dataset are currently in stock.
- Availability distribution shows 100% stock presence.

---

## ▶️ How to Run

### Install Dependencies

```bash
pip install pandas matplotlib seaborn numpy
```

### Run Analysis

```bash
python eda.py
```

---

## 📷 Output Visualizations

The project generates the following visualizations:

- ratings_distribution.png
- price_distribution.png
- availability_distribution.png

---

## 🎓 Learning Outcomes

Through this project, I learned:

- Data Cleaning Techniques
- Exploratory Data Analysis
- Statistical Interpretation
- Data Visualization
- Insight Generation

---

## 👩‍💻 Author

**Gowthami Perolla**

Department of Information Technology

CodeAlpha Data Analytics Internship

---

## 📜 License

This project is developed for educational and internship purposes.
