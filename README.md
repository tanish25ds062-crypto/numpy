🔢 NumPy Basics Notebook
📌 Overview

This notebook introduces NumPy (Numerical Python) — a fundamental library for numerical computing in Python. It is used for handling arrays, mathematical operations, and high-performance calculations.

NumPy is widely used in:

Data Science

Machine Learning

Scientific Computing

AI & Deep Learning

⚙️ Installation
pip install numpy
📥 Import Library
import numpy as np
🧠 What is NumPy?

NumPy is a Python library used to work with arrays and perform fast mathematical operations on large datasets.

📊 What is an Array?

An array is a collection of elements stored in a single variable.

Example:

arr = np.array([1, 2, 3, 4])
🚀 Topics Covered
1️⃣ Creating Arrays

From lists

Using built-in functions

np.array([1,2,3])
np.zeros((2,2))
np.ones((3,3))
np.arange(0,10,2)
2️⃣ Array Properties

Shape

Size

Data type

arr.shape
arr.size
arr.dtype
3️⃣ Indexing & Slicing

Access elements

Slice arrays

arr[0]
arr[1:3]
4️⃣ Mathematical Operations

Addition, subtraction

Multiplication, division

arr + 2
arr * 3
5️⃣ NumPy Functions

sum()

mean()

max()

min()

np.sum(arr)
np.mean(arr)
6️⃣ Random Module

Random numbers

Seed concept

np.random.rand(3)
np.random.randint(1,10)
np.random.seed(42)
7️⃣ Reshaping Arrays

Change dimensions

arr.reshape(2,2)
🎯 Key Learnings

Understanding NumPy arrays

Performing fast mathematical operations

Using built-in functions efficiently

Working with random numbers

Reshaping and manipulating data

📁 File Included

numpy.ipynb → Main notebook with examples

💡 Who is this for?

Beginners in Python

Students learning Data Science

Anyone starting with NumPy

🙌 Author Note

This notebook is designed to help beginners understand NumPy step by step with simple examples.
