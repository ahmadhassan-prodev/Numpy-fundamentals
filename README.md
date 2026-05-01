# NumPy Learning Repository

**A comprehensive hands-on collection for mastering NumPy — the fundamental library for numerical computing in Python.**

This repository contains Jupyter notebooks and detailed documentation covering core NumPy concepts, from basic array creation to advanced topics like broadcasting, vectorization, indexing, and multidimensional operations.

---

## Overview

This is a **learning and practice repository** focused on **NumPy**. It includes:

- Multiple Jupyter notebooks demonstrating key NumPy features
- A detailed handbook (`NumpyHandbook.pdf`) explaining concepts with examples and performance comparisons
- Code examples for array creation, manipulation, indexing, slicing, reshaping, vectorization, broadcasting, and mathematical operations

Perfect for beginners and intermediate Python developers looking to strengthen their foundation in scientific computing, data science, and machine learning.

---

## Repository Purpose

The goal of this repository is to provide clear, practical examples and explanations for learning **NumPy** effectively. It bridges the gap between Python lists and high-performance numerical arrays, demonstrating why and how NumPy is essential for data-intensive applications.

---

## Key Concepts Covered

### Core Topics:
- **NumPy Arrays vs Python Lists**
  - Performance comparison (speed & memory efficiency)
  - Vectorized operations

- **Array Creation**
  - From Python lists
  - Built-in functions: `np.zeros()`, `np.ones()`, `np.full()`, `np.eye()`, `np.arange()`, `np.linspace()`

- **Array Properties**
  - Shape, size, dimensions (`ndim`), data type (`dtype`)

- **Indexing and Slicing**
  - Basic and advanced indexing
  - Boolean masking
  - Fancy indexing
  - Views vs Copies (`.copy()`)

- **Array Manipulation**
  - Reshaping and flattening
  - Changing data types (`.astype()`)

- **Multidimensional Arrays**
  - 2D and 3D array handling
  - Axis-based operations (`axis=0`, `axis=1`)

- **Vectorization & Broadcasting**
  - Why loops are slow
  - Element-wise operations
  - Broadcasting rules and real-world examples (e.g., data normalization)

- **Mathematical & Statistical Functions**
  - `mean()`, `std()`, `var()`, `min()`, `max()`, `sum()`, `median()`, etc.
  - Cumulative operations and more

---

## Technologies Used

- **Python**
- **NumPy** (primary library)
- **Jupyter Notebooks** (`.ipynb`)

---

## Project Structure

```bash
Numpy/
├── Numpy_arrays.ipynb              # Basic array creation and properties
├── indexing_slicing.ipynb          # Indexing, slicing, views vs copies
├── reshaping_arrays.ipynb          # Reshape, flatten, fancy indexing
├── Vectorization.ipynb             # Vectorized operations and broadcasting
├── NumpyHandbook.pdf               # Comprehensive theoretical guide
└── (other supporting files)
```

**How to Use This Repository**

**Prerequisites**

- Python 3.x installed
- Jupyter Notebook or JupyterLab

**Installation**

Bash

_\# Clone the repository_

git clone <https://github.com/ahmadhassan-prodev/Numpy-fundamentals.git>

cd Numpy

_\# Install required packages_

pip install numpy jupyter

**Running the Notebooks**

- Launch Jupyter Notebook:

Bash

jupyter notebook

- Navigate to the Numpy/ folder and open any .ipynb file.
- Run the cells sequentially to follow along with the examples.

Alternatively, you can use **VS Code**, **Google Colab**, or any Jupyter-compatible environment.

**Learning Outcomes**

By studying this repository, you will learn how to:

- Create and manipulate efficient NumPy arrays
- Replace slow Python loops with fast vectorized operations
- Master indexing, slicing, and boolean masking for data selection
- Understand and apply broadcasting for elegant array operations
- Work confidently with multidimensional data
- Optimize memory usage through appropriate data types
- Perform common mathematical and statistical operations efficiently

These skills form the **foundation** for:

- Data Science
- Machine Learning
- Scientific Computing
- Image Processing
- Financial Analysis

**Key Takeaways from the Handbook**

- NumPy arrays are significantly **faster** and more **memory-efficient** than Python lists
- Vectorization + Broadcasting = cleaner, faster, and more readable code
- Understanding **axes** is crucial for multidimensional operations
- Choosing the right **dtype** can dramatically reduce memory usage

**Future Improvements (Optional Ideas)**

- Add exercises with solutions
- Include more real-world data science examples
- Add performance benchmarking visualizations
- Cover advanced topics (strides, memory layout, ufuncs)

**Notes**

- All notebooks were tested with **Python 3.13** and recent NumPy versions.
- The handbook (NumpyHandbook.pdf) serves as excellent supplementary reading alongside the code examples.
- Feel free to experiment and modify the code - that's the best way to learn!

**Contributing**

This is a personal learning repository. Suggestions and improvements are welcome via issues or pull requests.
