# Project 8 -- NumPy Analyzer

A beginner-friendly Jupyter Notebook project that demonstrates NumPy
array operations, numerical analysis, Object-Oriented Programming (OOP),
and basic data visualization.

## Project Overview

The **NumPy Analyzer** is a learning-focused data analysis toolkit. It
shows how to create and manipulate NumPy arrays, perform mathematical
and statistical calculations, and organize reusable functionality with a
Python class. The notebook also includes a menu-driven console
application.

## Objectives

-   Understand 1D, 2D, and 3D NumPy arrays.
-   Learn array indexing and slicing.
-   Combine and split arrays.
-   Perform element-wise arithmetic and matrix operations.
-   Search, sort, and filter array values.
-   Calculate aggregates and statistical measures.
-   Use a Python class to organize data-analysis operations.
-   Visualize sample data with a Matplotlib bar chart.
-   Explore a menu-driven NumPy Analyzer application.

## Technologies and Libraries

  Technology         Purpose
  ------------------ -----------------------------------------------------------
  Python 3           Programming language
  NumPy              Array creation, manipulation, mathematics, and statistics
  Matplotlib         Optional data visualization
  Jupyter Notebook   Interactive development and learning environment

## Project Structure

``` text
Project-8/
│
├── project 8.ipynb     # Main Jupyter Notebook
└── README.md           # Project documentation
```

If your notebook has a different filename, use that filename when
opening it.

## Installation

### 1. Install Python

Install Python 3 from [python.org](https://www.python.org/downloads/) if
it is not already installed.

### 2. Install Jupyter Notebook

Open Command Prompt or a terminal and run:

``` bash
python -m pip install notebook
```

### 3. Install the required libraries

``` bash
python -m pip install numpy matplotlib
```

### 4. Start Jupyter Notebook

Navigate to the folder containing the project and run:

``` bash
jupyter notebook
```

Open the Project 8 notebook in the browser.

## How to Run

1.  Open the notebook in Jupyter Notebook.
2.  Read each Markdown explanation before running its code.
3.  Run the learning examples in order using **Shift + Enter**.
4.  Run the Matplotlib chart section to view the sample subject-marks
    graph.
5.  Define the complete menu-driven application by running its project
    code cell.
6.  After the application code has been defined, run
    `run_numpy_analyzer()` in a new code cell to start the interactive
    menu.
7.  Enter the requested values in the notebook input prompts and choose
    **6** to exit.

**Note:** The notebook contains an application-launch example near the
beginning. The menu function is defined later in the notebook, so run
the launch command only after running the cell that defines
`run_numpy_analyzer()`. If needed, skip the early launch cell and start
the application at the end.

## Topics Covered

1.  **Import NumPy** -- Import the library using the common alias `np`.
2.  **Array Creation** -- Create 1D, 2D, and 3D arrays and inspect their
    shape and dimensions.
3.  **Indexing** -- Access individual elements, rows, and columns.
4.  **Slicing** -- Extract selected rows and columns from arrays.
5.  **Combining Arrays** -- Use `np.vstack()` and `np.hstack()`.
6.  **Splitting Arrays** -- Divide an array into equal sections with
    `np.split()`.
7.  **Mathematical Operations** -- Perform addition, subtraction,
    multiplication, and division.
8.  **Dot Product and Matrix Multiplication** -- Use `np.dot()` and the
    `@` operator.
9.  **Searching** -- Find matching positions with `np.where()` and check
    membership with `np.isin()`.
10. **Sorting** -- Sort rows, columns, and one-dimensional values.
11. **Filtering** -- Select values that satisfy a condition using
    Boolean masks.
12. **Aggregation** -- Calculate sum, mean, minimum, maximum, and
    median.
13. **Statistics** -- Calculate standard deviation, variance, and
    correlation.
14. **Object-Oriented Programming** -- Use the `DataAnalytics` class,
    constructor, helper methods, class method, and static method.
15. **Data Visualization** -- Create a bar chart of sample subject marks
    with Matplotlib.
16. **Menu-Driven Application** -- Use an interactive console menu for
    common array-analysis tasks.

## Menu-Driven Application

The integrated application provides these options:

1.  Create a NumPy array (1D, 2D, or 3D).
2.  Perform mathematical operations.
3.  Combine or split arrays.
4.  Search, sort, or filter arrays.
5.  Compute aggregates and statistics.
6.  Exit.

The application includes input validation and handles common errors,
such as incompatible array shapes and division by zero.

## Sample Data and Output

The notebook uses small sample arrays to demonstrate each operation.
Examples include:

-   A 2 × 3 array containing `10, 20, 30, 40, 50, 60`.
-   A second array containing values of `5` for arithmetic examples.
-   Study-hours and test-score data for a correlation example.
-   Sample marks for Maths, Science, English, and Computer in the bar
    chart.

The notebook includes separate expected-output examples. These are
illustrative results; run the code cells to reproduce the outputs.

## Practice Tasks

After completing the notebook, try the included exercises:

1.  Create a 1D array with 10 numbers and display its even values.
2.  Create two 3 × 3 arrays and calculate their matrix product.
3.  Find all values between 20 and 50 in an array.
4.  Calculate the correlation coefficient between two sets of
    measurements.
5.  Add a menu option that calculates the dot product of two compatible
    arrays.

## Learning Outcomes

After completing this project, you should be able to:

-   Create and inspect NumPy arrays of different dimensions.
-   Manipulate arrays using indexing, slicing, stacking, and splitting.
-   Apply common numerical and statistical functions.
-   Search, sort, and filter numerical data.
-   Build reusable class-based Python functionality.
-   Produce a basic data visualization.
-   Understand the structure of a simple menu-driven data-analysis
    program.

## Conclusion

Project 8 -- NumPy Analyzer brings together fundamental NumPy concepts,
basic statistics, Matplotlib visualization, and Object-Oriented
Programming in one interactive notebook. It is designed as a practical
beginner project for learning numerical computing with Python.

## Author

**Jaineel Shingala**
