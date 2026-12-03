# Python Data Science Projects

This repository contains two practical Python data analysis projects covering **data cleaning, exploratory data analysis, web scraping, feature engineering, and data visualisation**.

---

## Question 1: Cleaning and Analysing Tabular Data

### Project Overview

**Objective:** Clean and analyse a customer orders dataset to extract meaningful business insights using Python.

### Dataset

Use a publicly available **Customer Orders Dataset** from Kaggle or a pre-prepared CSV file containing the following columns:

- Order ID
- Customer Name
- Order Date
- Product Category
- Quantity
- Price
- Total Amount
- Country

The dataset should contain some missing values in the `Total Amount` column and inconsistent country formatting, such as:

- `usa`
- `U.S.A.`
- `United States`

### Tasks and Requirements

Perform the following data cleaning and analysis activities:

**1. Data Cleaning**
- Handle missing values in the `Total Amount` column.
- Identify and remove duplicate rows.
- Standardise country names in the `Country` column to ensure consistent formatting.

**2. Data Analysis**
- Aggregate total revenue for each product category.
- Identify the top 3 countries by total revenue.

**3. Data Visualisation**
- Create a bar chart showing total revenue by product category.
- Create a visualisation showing the top 3 countries by total revenue.

### Expected Deliverables

Submit the following:

1. **Cleaned Dataset:** A cleaned version of the dataset exported in CSV format.
2. **Jupyter Notebook:** A notebook containing the Python code, detailed steps, and explanations.
3. **Visualisations:** At least two visualisations:
   - Bar chart of revenue by product category.
   - Chart showing the top 3 countries by revenue.

---

## Question 2: Web Scraping and Feature Engineering

### Project Overview

**Objective:** Extract book information from a website, clean the scraped data, engineer new features, and perform basic analysis using Python.

### Data Source

Website: [Books to Scrape](http://books.toscrape.com/)

Books to Scrape is a beginner-friendly website specifically designed for practising web scraping.

### Tasks and Requirements

**1. Web Scraping**

Using Python's `requests` and `BeautifulSoup` libraries, scrape the following information for all books displayed on the homepage:

- Book Title
- Price
- Rating
- Availability Status

Store the extracted information in a Pandas DataFrame and export it as a CSV file.

**2. Data Cleaning**

Clean the extracted dataset by performing the following operations:

- Convert book prices from strings to numerical values by removing currency symbols such as `£`.
- Convert book ratings into numerical values.

For example:

| Original Rating | Numerical Rating |
|---|---:|
| One | 1 |
| Two | 2 |
| Three | 3 |
| Four | 4 |
| Five | 5 |

**3. Feature Engineering**

Create a new column called `Price Category` to classify books based on their prices:

| Condition | Category |
|---|---|
| Price < £20 | Affordable |
| Price ≥ £20 | Expensive |

**4. Data Analysis**

- Calculate the average rating of Affordable books.
- Calculate the average rating of Expensive books.
- Compare the average ratings between both categories.

**5. Data Visualisation**

Create the following visualisations:

- **Pie Chart:** Show the proportion of Affordable versus Expensive books.
- **Bar Chart:** Compare the average ratings of Affordable and Expensive books.

### Expected Deliverables

Submit the following:

1. **Final CSV Dataset:** A CSV file containing the scraped, cleaned, and engineered book data.
2. **Jupyter Notebook:** A notebook containing the Python code and step-by-step explanations.
3. **Visualisations:** At least two visualisations:
   - Pie chart showing the proportion of Affordable versus Expensive books.
   - Bar chart comparing average ratings by price category.

---

## Tools and Technologies

The following Python libraries and tools are recommended for completing both projects:

| Tool / Library | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Requests | Sending HTTP requests |
| BeautifulSoup | Web scraping |
| Jupyter Notebook | Writing and documenting Python code |

## Repository Structure

```text
Python-Data-Analysis-Projects/
│
├── Question_1_Data_Cleaning/
│   ├── customer_orders.csv
│   ├── cleaned_customer_orders.csv
│   └── Question_1_
