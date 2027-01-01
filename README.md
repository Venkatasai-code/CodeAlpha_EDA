# CodeAlpha Data Analytics Internship: Task 2

## Exploratory Data Analysis (EDA)

### Project Overview
This project performs Exploratory Data Analysis on a book dataset collected from Books to Scrape. The objective is to understand book prices, ratings, and availability using Python data analysis and visualization libraries.

### Dataset Information
- Total records: 1,000 books
- Total columns: 4
- Columns: Book Name, Price, Rating, Availability
- Missing values: 0
- Duplicate records: 0

### Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

### Analysis Performed
1. Loaded and inspected the dataset.
2. Checked dataset dimensions and data types.
3. Identified missing values and duplicate records.
4. Calculated descriptive statistics.
5. Analysed book rating distribution.
6. Analysed book availability.
7. Created a price distribution histogram.
8. Created a rating distribution bar chart.
9. Compared book prices across rating categories using a box plot.
10. Calculated average price by rating.
11. Calculated the correlation between price and rating.

### Key Findings
- Average book price: £35.07
- Minimum book price: £10.00
- Maximum book price: £59.99
- Average book rating: 2.92 out of 5
- Most common rating: 1 star (226 books)
- All 1,000 books are marked as in stock.
- 4-star books have the highest average price (£36.09).
- Correlation between price and rating: 0.028, indicating a negligible linear relationship.

### Visualizations
The following visualizations were created and saved in the `visualizations` folder:
- Price Distribution Histogram
- Rating Distribution Bar Chart
- Book Price vs Rating Box Plot
- Average Book Price by Rating Bar Chart

### Project Structure

```text
CodeAlpha_EDA/
│
├── dataset/
│   └── books_data_cleaned.csv
│
├── notebooks/
│   └── EDA_Analysis.ipynb
│
├── visualizations/
│   ├── price_distribution.png
│   ├── rating_distribution.png
│   ├── price_vs_rating.png
│   └── average_price_by_rating.png
│
├── README.md
└── requirements.txt
```

### How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `notebooks/EDA_Analysis.ipynb`.
5. Run the notebook cells to reproduce the analysis.

### Conclusion
The EDA helped identify patterns in book prices, ratings, and availability. The analysis showed that book prices and ratings have almost no linear relationship. The dataset contains no missing or duplicate records and is suitable for further exploratory analysis.