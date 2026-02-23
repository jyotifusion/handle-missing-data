Overview
The goal of this experiment is to explore data cleaning processes, specifically focusing on how to manage incomplete information within a student-related dataset. The notebook provides a step-by-step workflow from initial data inspection to applying transformation methods.

Key Features
Data Inspection: Using methods like .columns and .shape to understand the data structure.

Missing Value Identification: Detecting NaN or null values within specific columns.

Data Transformation: Adding derived columns (e.g., a "result" column) based on existing data.

Handling Strategies: Practical implementation of common strategies for dealing with missing entries.

Dataset Structure
The experiment utilizes a student dataset containing the following attributes:

student_id: Unique identifier for each student.

name: Name of the student.

gender: Student's gender.

marks: Academic scores.

attendance: Student attendance percentage.

city: City of residence.

result: A derived field based on academic performance.

Techniques Used
Pandas: Used for data manipulation, column management, and inspecting data frames.

Python 3: The core programming language used for logic and data processing.

Exploratory Data Analysis (EDA): Initial assessment of data quality and completeness.

Installation
To run this notebook locally, ensure you have the following installed:

Python 3.x

Pandas library

Jupyter Notebook or a similar environment

Bash

pip install pandas
Usage
Clone the repository.

Open the handle-missing-data.ipynb file in Google Colab or Jupyter Notebook.

Follow the sequential cells to see how data is loaded, inspected, and cleaned.
