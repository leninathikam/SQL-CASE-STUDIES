# SQL Case Studies Repository

A comprehensive collection of **5 real-world SQL case studies** designed to build and strengthen SQL skills. Each case study includes data creation, insertion, and advanced exploratory analysis queries covering multiple industries and domains.

## 📋 Table of Contents

- [Overview](#overview)
- [Case Studies](#case-studies)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Database Compatibility](#database-compatibility)
- [Case Study Details](#case-study-details)
- [Learning Objectives](#learning-objectives)
- [Contributing](#contributing)

---

## 🎯 Overview

This repository contains 5 practical SQL case studies covering:
- **Cricket Analytics** (IPL & T20I)
- **Flight Operations** (Airlines & Airports)
- **Healthcare Management** (Hospital Patient Management)
- **Retail Analytics** (Superstore Sales)

Each case study provides:
- ✅ Complete database schema with table definitions
- ✅ Sample data insertion scripts
- ✅ Complex analytical queries with real-world problem statements
- ✅ Window functions, CTEs, and advanced SQL techniques

---

## 📚 Case Studies

### Case Study 1: IPL (Indian Premier League) Cricket Analysis
**Focus:** Sports Analytics, Data Aggregation, Ranking

- **Database:** IPL Team & Player Information
- **Files:**
  - `IPL_InsertData.sql` - Create table and insert player data
  - `IPL_DataExploration.sql` - Analytical queries
  
**Key Concepts:**
- Basic SELECT, INSERT, WHERE clauses
- GROUP BY and ORDER BY operations
- Aggregate functions (COUNT, SUM, AVG)

---

### Case Study 2: T20I International Cricket Statistics
**Focus:** Time-Series Analysis, Match Statistics, Team Performance

- **Database:** International T20 Match Records
- **Files:**
  - `T20I_InsertData.sql` - Create table and insert match data
  - `T20I_DataExploration.sql` - Performance analysis queries

**Key Concepts:**
- YEAR() and DATE functions
- Window functions (DENSE_RANK, ROW_NUMBER)
- String manipulation (SUBSTRING, CHARINDEX)
- Complex filtering with wildcards

**Sample Queries:**
- Identify matches between specific teams with results
- Rank teams by wins using window functions
- Calculate average winning margins by team

---

### Case Study 3: Flights & Airlines Operations
**Focus:** Relational Database Design, JOIN Operations, Business Metrics

- **Database:** Flight operations, airline information, airports, tickets
- **Files:**
  - `Flights_InsertData.sql` - Create tables and populate data
  - `Flights_DataExploration.sql` - Operational analytics

**Key Concepts:**
- Multiple table JOINs (INNER, OUTER)
- Relationships between entities
- Business metric calculations
- Airport traffic analysis

---

### Case Study 4: Hospital Patient Management System
**Focus:** Complex Data Modeling, Dimensional Tables, Healthcare Analytics

- **Database:** Comprehensive hospital management system with dimensional design
- **Files:**
  - `Hospital_CreateTable.sql` - Schema with foreign keys and constraints
  - `Hospital_Insert_Dept_Treatment_Diagnosis_PayMethod_Data.sql`
  - `Hospital_Insert_Patient_Doctors_Data.sql`
  - `Hospital_Insert_PatientVisits_Data.sql`
  - `Hospital_DataExploration.sql` - Medical and financial analytics

**Key Concepts:**
- Dimensional modeling (Fact & Dimension tables)
- Composite keys and referential integrity
- Data split across multiple time periods (2020-2021, 2022-2023)
- Healthcare-specific metrics

**Tables:**
- Dimension tables: Patient, Doctor, Department, Diagnosis, Treatment, PaymentMethod
- Fact table: PatientVisits (split by year range)

---

### Case Study 5: Superstore Sales Analytics
**Focus:** Retail Data Analysis, Time-Based Aggregations, Customer Segmentation

- **Database:** Customer, Products, Sales, Shipping, and Target Sales data
- **Files:**
  - `SuperstoreSales_CreateTables.sql` - Create all tables
  - `SuperstoreSales_InsertData.sql` - Insert sample dataset
  - `SuperstoreSales_DataExploration.sql` - Retail analytics queries

**Key Concepts:**
- Multi-table datasets
- Date function operations (DATEFROMPARTS, MONTH, YEAR)
- Customer analytics and segmentation
- Sales performance metrics
- Shipping and delivery analysis

**Sample Queries:**
- Top customers by total sales
- Monthly sales trends and YoY comparison
- Product performance analysis
- Shipping efficiency metrics

---

## 📁 Project Structure

```
SQL-CASE-STUDIES/
├── README.md
├── Case Study 1 (IPL)/
│   ├── IPL_InsertData.sql
│   └── IPL_DataExploration.sql
├── Case Study 2 (T20I)/
│   ├── T20I_InsertData.sql
│   └── T20I_DataExploration.sql
├── Case Study 3 (Flights)/
│   ├── Flights_InsertData.sql
│   └── Flights_DataExploration.sql
├── Case Study 4 (Hospital)/
│   ├── Hospital_CreateTable.sql
│   ├── Hospital_Insert_Dept_Treatment_Diagnosis_PayMethod_Data.sql
│   ├── Hospital_Insert_Patient_Doctors_Data.sql
│   ├── Hospital_Insert_PatientVisits_Data.sql
│   └── Hospital_DataExploration.sql
└── Case Study 5 (Superstore Sales)/
    ├── SuperstoreSales_CreateTables.sql
    ├── SuperstoreSales_InsertData.sql
    └── SuperstoreSales_DataExploration.sql
```

---

## 🚀 Getting Started

### Prerequisites
- SQL Server 2016+ (or MySQL/PostgreSQL with syntax modifications - see below)
- Database client (SQL Server Management Studio, MySQL Workbench, pgAdmin, etc.)
- Basic SQL knowledge recommended

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/leninathikam/SQL-CASE-STUDIES.git
   cd SQL-CASE-STUDIES
   ```

2. **Create a new database**
   ```sql
   CREATE DATABASE SQL_CaseStudies;
   USE SQL_CaseStudies;
   ```

3. **Execute case study scripts** (in order for each case study)
   - For Case Studies 1, 2, 3, 5: Run `*_InsertData.sql` files
   - For Case Study 4: Run table creation first, then insert scripts in order

4. **Run exploration queries**
   - Execute queries from `*_DataExploration.sql` files
   - Modify queries, add filters, and experiment

---

## 🗄️ Database Compatibility

### Originally Written For: **SQL Server**

The scripts use SQL Server syntax. To use with other databases:

#### **MySQL Compatibility**
- Replace `NVARCHAR(n)` → `VARCHAR(n)`
- Replace `SELECT TOP n` → `SELECT ... LIMIT n`
- Replace `CHARINDEX()` → `INSTR()`

#### **PostgreSQL Compatibility**
- Replace `NVARCHAR(n)` → `VARCHAR(n)`
- Replace `SELECT TOP n` → `SELECT ... LIMIT n`
- Replace `CHARINDEX()` → `POSITION(...IN...)`
- Replace `YEAR(date)` → `EXTRACT(YEAR FROM date)`
- Window functions (DENSE_RANK, ROW_NUMBER) work natively ✓

---

## 🎓 Learning Objectives

By working through these case studies, you will master:

### SQL Fundamentals
- ✅ SELECT, WHERE, ORDER BY, GROUP BY
- ✅ INSERT, UPDATE, DELETE operations
- ✅ Aggregate functions (COUNT, SUM, AVG, MIN, MAX)

### Intermediate Skills
- ✅ INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN
- ✅ Subqueries and CTEs (Common Table Expressions)
- ✅ CASE statements and conditional logic
- ✅ String manipulation functions

### Advanced Techniques
- ✅ Window functions (ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD)
- ✅ Partitioning and analytical functions
- ✅ Complex aggregations across dimensions
- ✅ Date/time functions and calculations
- ✅ Data pivoting and reshaping

### Business Analysis Skills
- ✅ KPI calculations
- ✅ Trend analysis and time-series queries
- ✅ Segment analysis and customer behavior
- ✅ Performance metrics and benchmarking

---

## 📖 How to Use This Repository

1. **For Learning:** Start with Case Study 1 (simplest), progress to Case Study 4 (most complex)
2. **For Practice:** Modify the provided queries, add new metrics, and test your understanding
3. **For Interviews:** Use these as template case studies for SQL interview preparation
4. **For Teaching:** Adapt these case studies for SQL courses or training programs

### Suggested Learning Path
```
Case Study 1 (IPL) 
    ↓ (Basic aggregations)
Case Study 2 (T20I)
    ↓ (Window functions & date operations)
Case Study 3 (Flights)
    ↓ (Multiple JOINs)
Case Study 5 (Superstore Sales)
    ↓ (Retail analytics complexity)
Case Study 4 (Hospital)
    ↓ (Advanced dimensional modeling)
```

---

## 💡 Sample Query Example

### From Case Study 2 (T20I Cricket)
**Question:** Rank teams by total wins in 2024

**SQL Server:**
```sql
SELECT Winner, COUNT(*) AS NumberOfWins,
       DENSE_RANK() OVER(ORDER BY COUNT(*) DESC) AS Rank_Assigned
FROM T20I
WHERE YEAR(MatchDate) = 2024 AND Winner NOT IN('tied', 'no result')
GROUP BY Winner;
```

**PostgreSQL:**
```sql
SELECT Winner, COUNT(*) AS NumberOfWins,
       DENSE_RANK() OVER(ORDER BY COUNT(*) DESC) AS Rank_Assigned
FROM T20I
WHERE EXTRACT(YEAR FROM MatchDate) = 2024 AND Winner NOT IN('tied', 'no result')
GROUP BY Winner;
```

---

## 🤝 Contributing

Contributions are welcome! You can help by:
- Adding more exploratory queries to existing case studies
- Converting scripts to MySQL/PostgreSQL compatibility
- Improving data quality or adding more realistic datasets
- Creating documentation for specific queries
- Adding performance optimization tips

### Steps to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-improvement`)
3. Commit your changes (`git commit -m 'Add your improvement'`)
4. Push to the branch (`git push origin feature/your-improvement`)
5. Open a Pull Request

---

## 📝 License

This project is open-source and available under the **MIT License** - feel free to use it for learning and teaching purposes.

---

## 🔗 Resources

- [SQL Server Documentation](https://docs.microsoft.com/en-us/sql/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Window Functions Tutorial](https://www.sql-tutorial.com/sql-window-functions/)

---

## 📧 Support

If you have questions or need help:
- Open an issue in the GitHub repository
- Check existing issues for similar questions
- Review the case study files for detailed comments

---

**Happy Learning! 🚀 SQL Skills Await!**