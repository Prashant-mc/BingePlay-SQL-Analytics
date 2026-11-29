# BingePlay – OTT Streaming Analytics

**An end-to-end SQL analytics project exploring user engagement, subscription revenue, content performance, and customer churn for a fictional OTT streaming platform.**

---

## Overview

BingePlay is an OTT streaming analytics project developed to explore business intelligence through SQL and Python.

The project analyzes streaming platform data to uncover insights into subscription trends, user viewing behaviour, content ratings, binge-watching patterns, customer upgrades, and potential churn signals.

Using MySQL for data querying and Python for database connectivity and analysis, this project addresses 12 business questions across three levels of SQL complexity.

## Project Objectives

- Analyze monthly recurring subscription revenue.
- Identify monthly user signup trends.
- Understand device-wise viewing behaviour.
- Evaluate content ratings and performance.
- Identify binge-watching patterns.
- Analyze subscription upgrades.
- Detect consecutive-week user engagement.
- Identify potential customer churn signals.

## Technology Stack

| Technology | Purpose |
|---|---|
| MySQL | Database management and SQL analysis |
| Python | Database connectivity and analysis |
| Pandas | Query result handling |
| SQLAlchemy | Database connectivity |
| PyMySQL | MySQL driver |
| Jupyter Notebook | Interactive analysis |

## Database Overview

The project uses five relational database tables:

| Table | Description |
|---|---|
| `users` | User profiles and signup information |
| `subscriptions` | Subscription plans and payment status |
| `shows` | Streaming content and show information |
| `watch_sessions` | User viewing activity |
| `ratings` | User ratings for streaming content |

## Analytical Modules

### 1. SQL Foundations
- Active subscription revenue
- Monthly signup trends
- Device analytics
- Rating distribution
- Original vs acquired content analysis

### 2. Joins and Subqueries
- Binge-day detection
- Users who never watched content
- Subscription plan analysis
- Upgrade success analysis
- Cliffhanger comeback detection

### 3. Advanced SQL Analytics
- Consecutive-week engagement using gaps-and-islands
- Churn signal detection using monthly viewing activity

## SQL Concepts Applied

- Filtering and sorting
- Aggregate functions
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Subqueries
- EXISTS and NOT EXISTS
- Common Table Expressions (CTEs)
- Window functions
- ROW_NUMBER() and LAG()
- Conditional aggregation
- Self-joins
- Gaps-and-islands analysis

## Project Structure

```text
BingePlay-SQL-Analytics/
│
├── README.md
├── .gitignore
│
├── data/
│   └── bingeplay_setup.sql
│
├── notebooks/
│   ├── .gitkeep
│   └── bingeplay_prashanth.ipynb
```

## Getting Started

### Prerequisites

- Python 3.x
- MySQL Server
- Jupyter Notebook

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/BingePlay-OTT-Analytics.git
```

### 2. Navigate to the project directory

```bash
cd BingePlay-OTT-Analytics
```

### 3. Install Python dependencies

```bash
pip install pandas sqlalchemy pymysql jupyter
```

### 4. Set up the database

Open MySQL Workbench or your MySQL client.

Execute the SQL script:

```text
data/bingeplay_setup.sql
```

This creates the BingePlay database and its required tables and sample records.

### 5. Configure database connectivity

Configure your MySQL connection in the notebook using your own local database credentials.

Do not commit passwords or other sensitive credentials to GitHub.

### 6. Run the notebook

```bash
jupyter notebook
```

Open:

`notebooks/bingeplay_analysis.ipynb`

Execute the notebook cells to reproduce the analysis.

## Project Outcomes

The analysis addresses 12 business questions covering:

- Subscription revenue and growth.
- User acquisition and engagement.
- Content consumption patterns.
- Subscription upgrades.
- Customer retention and churn signals.

The notebook includes SQL queries, executed outputs, numerical answers, and interpretations.

## Learning Outcomes

Through this project, I explored how SQL can be applied to practical business analytics problems, including complex joins, analytical window functions, user behaviour analysis, and churn detection.

## Acknowledgements

Project developed as part of the Data Analytics & Data Science learning track at The Unlox Academy.

---

**Author:** Prashanth M C

**Project Domain:** Data Analytics | SQL | OTT Streaming Analytics
