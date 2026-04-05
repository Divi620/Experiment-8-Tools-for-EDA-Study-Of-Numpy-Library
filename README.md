# Experiment-8-Tools-for-EDA-Study-Of-Numpy-Library
# AIM : Tools for EDA - Study Of Numpy Library
## Objective
To understand the NumPy library and explore its essential functions and features that are widely used in **Exploratory Data Analysis (EDA)** and scientific computing in Python.
## THEORY-
### What is NumPy?
- NumPy (Numerical Python) is the fundamental package for scientific computing in Python.
- It provides support for large, multi-dimensional arrays and matrices.
- Offers a large collection of high-level mathematical functions to operate on these arrays.
- NumPy arrays are faster and more memory-efficient than Python lists.
- Most data analysis libraries (pandas, matplotlib, scikit-learn, etc.) are built on top of NumPy.

### Key Concepts Covered

### 1. Creating NumPy Arrays
- From Python lists or tuples
- Using special functions to create arrays filled with zeros, ones, identity matrix, etc.

Examples:
- 1D array: numbers like 10, 20, 30, 40
- 2D array: matrix with 2 rows and 3 columns

### 2. Array Attributes
- ndim : number of dimensions (1 for 1D, 2 for 2D, etc.)
- shape : tuple showing size of each dimension (rows, columns)
- dtype : data type of array elements (int64, float64, etc.)

### 3. Special Array Creation Functions
- zeros(shape) : creates array filled with 0.0
- ones(shape) : creates array filled with 1.0
- eye(n) : creates n × n identity matrix (1 on diagonal, 0 elsewhere)
- arange(start, stop, step) : creates evenly spaced values (similar to range)
- linspace(start, stop, num) : creates evenly spaced numbers including endpoints

### 4. Arithmetic Operations on Arrays
- Element-wise operations (addition, subtraction, multiplication, division)
- Scalar operations: add/subtract/multiply/divide entire array by a single number

Examples:
- Multiply every element by 2
- Add 5 or 10 to every element

### 5. Statistical / Aggregation Functions
- sum() : total of all elements
- mean() : average value
- median() : middle value (50th percentile)
- max() : largest value
- min() : smallest value

These functions work on both 1D and 2D arrays.

### 6. Important Features of NumPy Arrays
- Homogeneous: all elements must be of the same data type
- Fixed size: cannot be resized after creation (unlike Python lists)
- Supports broadcasting: operations between arrays of different shapes under certain rules
- Very fast vectorized operations (no explicit loops needed)
- Memory efficient compared to Python lists

## Summary of Functions Studied

- Array creation: np.array(), np.zeros(), np.ones(), np.eye(), np.arange(), np.linspace()
- Attributes: .ndim, .shape, .dtype
- Arithmetic: +, -, *, / (with scalars or arrays)
- Statistics: np.sum(), np.mean(), np.median(), np.max(), np.min()

## Why NumPy is Important for EDA?
- Fast handling of numerical data
- Basis for pandas DataFrames and Series
- Efficient computation of summary statistics
- Easy manipulation of large datasets
- Foundation for visualization (matplotlib), machine learning (scikit-learn), etc.

## Conclusion
NumPy is one of the most important libraries in the Python data science ecosystem.  
Understanding how to create arrays, check their properties, perform element-wise operations, and compute basic statistics lays the foundation for more advanced data analysis tasks.
