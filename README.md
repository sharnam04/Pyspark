# 🚀 PySpark + Databricks Learning Repository

A hands-on PySpark and Databricks practice repository covering:

* Data Reading
* Schema Handling
* Data Transformations
* Joins
* Window Functions
* Spark SQL
* Data Writing
* Real-world PySpark Operations

Built while learning modern Databricks (Unity Catalog + Volumes) and PySpark Data Engineering concepts. 

---

# 📌 Tech Stack

* Apache Spark
* PySpark
* Databricks
* Spark SQL
* Delta Lake
* Unity Catalog
* Git & GitHub

---

# 📂 Topics Covered

## 📖 Data Reading

* CSV Reading
* JSON Reading
* Reading from Volumes
* Infer Schema
* Custom Schema Definition

## 🧱 Schema Management

* DDL Schema
* StructType & StructField
* Nested Struct Handling
* Type Casting

## 🔄 Data Transformations

* select()
* alias()
* withColumn()
* withColumnRenamed()
* filter()
* regexp_replace()
* split()
* explode()
* array_contains()

## 📊 Aggregations

* groupBy()
* countDistinct()
* collect_list()
* pivot()

## 🔗 Joins

* Inner Join
* Left Join
* Right Join
* Anti Join

## 🪟 Window Functions

* row_number()
* rank()
* dense_rank()
* cumulative sum

## 🧠 Spark SQL

* Temp Views
* SQL Queries in Databricks

## 💾 Data Writing

* CSV
* JSON
* Parquet
* Delta Tables
* saveAsTable()
* overwrite / append / ignore / error modes

---

# 📁 Repository Structure

```bash
Pyspark/
│
├── PySpark_Tutorial.ipynb
├── README.md
└── datasets/
```

---

# ⚡ Key Learnings

* Modern Databricks uses Unity Catalog & Volumes instead of classic DBFS
* Delta is default format for managed tables
* CSV doesn’t support nested structs
* Parquet/Delta support complex data types
* Understanding overwrite vs append vs ignore vs error modes
* Spark transformations are immutable

---

# 🛠 Sample Operations

## Reading JSON from Volume

```python
df = spark.read \
.option("multiline",False) \
.json("/Volumes/workspace/default/myvolume/drivers.json")
```

## Creating Delta Table

```python
df.write \
.format('delta') \
.mode('overwrite') \
.saveAsTable('default.my_table')
```

## Window Function Example

```python
df.withColumn(
    'rank',
    dense_rank().over(Window.orderBy('nationality'))
)
```

---

# 📚 Concepts Practiced

✅ Spark DataFrames
✅ Transformations & Actions
✅ Spark SQL
✅ Window Functions
✅ PySpark Functions
✅ Delta Lake
✅ Databricks Volumes
✅ Unity Catalog
✅ Data Engineering Fundamentals

---

# 🎯 Goal

This repository is part of my Data Engineering learning journey focused on:

* PySpark
* Databricks
* Delta Lake
* Modern Lakehouse Architecture
* ETL Pipelines

---

# 👨‍💻 About Me

**Sharnam Kansal**
Data Engineer | PySpark | Databricks | Microsoft Fabric | SQL

* DP-600 Certified
* DP-700 Certified
* Experience with PySpark, Fabric, ADF, Databricks, SQL & Power BI

---

# ⭐ If you found this useful

Feel free to:

* Star the repository
* Fork it
* Connect with me on LinkedIn

---

# 🔗 Repository

[GitHub Repo - Pyspark](https://github.com/sharnam04/Pyspark?utm_source=chatgpt.com)
