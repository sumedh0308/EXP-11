Here’s a clean, **practical lab-style writeup** for your Experiment 11 based on your notebook:

---

# **Experiment 11: Create Dataset and Load Dataset**

## **1. Aim**

To create a dataset using Python and load datasets from CSV files using the Pandas library, and perform basic data inspection and analysis.

---

## **2. Theory**

A **dataset** is a structured collection of data that can be analyzed to extract useful information. In data science and machine learning, datasets are typically stored in formats like CSV (Comma-Separated Values).

### **Pandas Library**

*  **Pandas** is a powerful Python library used for data manipulation and analysis.
* It provides two main data structures:

  * **Series** (1D)
  * **DataFrame** (2D table)

### **Key Operations**

* **Creating dataset**: Using dictionaries or arrays
* **Saving dataset**: `to_csv()`
* **Loading dataset**: `read_csv()`
* **Exploring dataset**:

  * `.shape` → dimensions
  * `.size` → total elements
  * `.info()` → structure and data types
  * `.describe()` → statistical summary
  * `.head()`, `.tail()` → preview data

### **Data Cleaning Concepts**

* Handling missing values → `.isnull().sum()`
* Removing duplicates → `.duplicated()`
* Unique values → `.nunique()`

---

## **3. Algorithm**

### **Part A: Creating Dataset**

1. Start
2. Import the Pandas library
3. Create a dictionary with required data (Roll_no, Gender, Department, CGPA)
4. Convert dictionary into a DataFrame using `pd.DataFrame()`
5. Save dataset as CSV using `to_csv()`
6. Display dataset
7. Stop

---

### **Part B: Loading and Exploring Dataset**

1. Start
2. Import Pandas and NumPy libraries
3. Load CSV file using `pd.read_csv()`
4. Display dataset
5. Check dataset dimensions using `.shape`
6. Check total elements using `.size`
7. Display structure using `.info()`
8. View first rows using `.head()`
9. View last rows using `.tail()`
10. Display random samples using `.sample()`
11. Display column names using `.columns`
12. Generate statistical summary using `.describe()`
13. Check missing values using `.isnull().sum()`
14. Check duplicate records using `.duplicated().sum()`
15. Count unique values using `.nunique()`
16. Stop

---

## **4. Result**

* Successfully created a dataset and saved it as a CSV file.
* Loaded an external dataset.
* Performed data inspection and basic analysis using Pandas functions.

---

