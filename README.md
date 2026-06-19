# 📚 Analysis of Bestselling Amazon Books

This project performs Exploratory Data Analysis (EDA) on Amazon's bestselling books dataset to uncover trends, patterns, and insights related to book popularity, pricing, ratings, genres, and authors. Using Python data analysis and visualization libraries, the project investigates what factors contribute to a book becoming a bestseller.

---

## 📌 Project Overview

Amazon's bestseller lists provide valuable insights into consumer reading preferences and publishing trends. This project analyzes bestselling books to answer questions such as:

- Which authors appear most frequently among bestsellers?
- How do ratings influence book popularity?
- What genres dominate the bestseller charts?
- How do book prices vary across categories?
- What trends can be observed over time?

The project uses data cleaning, statistical analysis, and visualizations to transform raw data into actionable insights.

---

## 🎯 Objectives

- Explore bestselling book trends
- Analyze author performance
- Compare fiction and non-fiction categories
- Investigate ratings and reviews
- Visualize key insights through charts and graphs

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📂 Dataset Overview

The dataset contains information about Amazon bestselling books, including:

| Feature | Description |
|-----------|-------------|
| Name | Book title |
| Author | Author name |
| User Rating | Average rating |
| Reviews | Number of reviews |
| Price | Book price |
| Year | Year of bestseller ranking |
| Genre | Fiction or Non Fiction |

---

## 🔍 Data Analysis Workflow

```text
Dataset Collection
        │
        ▼
 Data Cleaning
        │
        ▼
 Exploratory Analysis
        │
        ▼
 Statistical Insights
        │
        ▼
 Data Visualization
        │
        ▼
 Business Conclusions
```

---

## 🧹 Data Preprocessing

The dataset undergoes several preprocessing steps:

- Handling missing values
- Checking data types
- Removing duplicates
- Data validation
- Feature exploration

Example:

```python
import pandas as pd

books = pd.read_csv("bestsellers.csv")

books.info()
books.describe()
```

---

## 📊 Exploratory Data Analysis

### Author Analysis

Identify:

- Most successful authors
- Number of bestselling titles per author
- Author popularity trends

Example:

```python
books['Author'].value_counts().head(10)
```

---

### ⭐ Ratings Analysis

Analyze:

- Average ratings
- Rating distribution
- Relationship between ratings and reviews

Example:

```python
books['User Rating'].describe()
```

---

### 💰 Price Analysis

Investigate:

- Average book price
- Price distribution
- Most expensive and least expensive books

Example:

```python
books['Price'].mean()
```

---

### 📖 Genre Analysis

Compare:

- Fiction vs Non Fiction
- Genre popularity
- Rating differences between genres

Example:

```python
books['Genre'].value_counts()
```

---

### 📝 Reviews Analysis

Study:

- Most reviewed books
- Review distribution
- Correlation between reviews and ratings

Example:

```python
books.sort_values('Reviews', ascending=False)
```

---

## 📈 Data Visualization

Visualizations used in the project include:

- Bar Charts
- Histograms
- Scatter Plots
- Count Plots
- Box Plots
- Correlation Analysis

Example:

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.countplot(data=books, x='Genre')
plt.show()
```

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/your-username/Analyze-Bestselling-Amazon-Books.git
cd Analyze-Bestselling-Amazon-Books
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

### Launch Notebook

```bash
jupyter notebook Analyze_Bestselling_Amazon_Books.ipynb
```

---

## 📁 Project Structure

```text
Analyze-Bestselling-Amazon-Books/
│
├── Analyze_Bestselling_Amazon_Books.ipynb
├── amazon_bestsellers.csv
├── README.md
└── visualizations/
```

