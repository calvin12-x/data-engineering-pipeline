# 🚀 Data Engineering Pipeline (ETL System)

## 📌 Overview
This project demonstrates an end-to-end ETL pipeline using Python. It extracts data from an API, transforms it into structured format, and loads it into a PostgreSQL database for analytics.

---

## 🧱 Architecture Flow

API → Extract → Transform → Load → PostgreSQL

---

## ⚙️ Tech Stack
- Python
- PostgreSQL
- REST API (FakeStore API)
- ETL Concepts
- Data Modeling Basics

---

## 🔄 Pipeline Steps

### 1. Extract
Pulls raw product data from external API.

### 2. Transform
Cleans and structures data:
- Removes nulls
- Converts data types
- Extracts business fields

### 3. Load
Stores processed data into PostgreSQL table.

---

## 🗄️ Database Table

sales (
    product TEXT,
    price FLOAT,
    category TEXT
)

---

## 🚀 How to Run

```bash
python data_pipeline.py
