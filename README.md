# python-data-structures-practice

Python code, runnable at [pythoncompiler.io](https://pythoncompiler.io)

<!-- pythoncompiler:files -->
## Run these files in your browser

No setup needed. Each badge opens the file in a free online Python editor and runs it there.

| File | |
| --- | --- |
| [`notebook.ipynb`](./notebook.ipynb) | [![Run in Python Compiler](https://pythoncompiler.io/badge-run.svg)](https://pythoncompiler.io/?gh=B2-muhammed/python-data-structures-practice/main/notebook.ipynb) |

Made with [pythoncompiler.io](https://pythoncompiler.io/?utm_source=github&utm_medium=practice-repo) - the free online Python compiler.
<!-- /pythoncompiler:files -->

---

## 📖 Project Overview

**Python Data Structures Practice** is a structured, hands-on Python learning project focused on strengthening programming fundamentals, data structures, problem-solving and reusable code development.

The project supports my independent learning journey alongside my **MSc Artificial Intelligence studies at the University of the West of England (UWE Bristol)**.

Through interactive notebooks and practical exercises, I explore essential Python concepts and develop skills relevant to data analysis, statistical inference and machine learning.

### 🎯 Learning Objectives

- Strengthen Python programming fundamentals.
- Understand Python lists and their operations.
- Practise indexing, slicing and sorting.
- Apply list comprehensions.
- Manipulate nested lists.
- Develop reusable Python functions.
- Improve debugging and problem-solving skills.
- Organise Python code into structured modules.
- Build foundations for data analysis and machine learning.

---

## 🛠️ Technologies and Tools

| Technology | Purpose |
|------------|---------|
| Python 3.13 | Programming language |
| Python Standard Library | Built-in programming utilities |
| Jupyter Notebooks | Interactive coding and experimentation |
| pythoncompiler.io | Browser-based Python development |
| GitHub | Version control and documentation |
| Microsoft Copilot | AI-assisted learning and code review |

---

## 📚 Topics Covered

### 1. Python List Basics

- Creating and modifying lists
- Accessing list elements
- Adding and removing elements
- Counting list items
- Handling empty lists

### 2. Indexing and Slicing

- Positive and negative indexing
- Extracting list subsets
- Reversing lists
- Working with slice notation

### 3. List Methods and Sorting

- `append()`
- `remove()`
- `count()`
- `sorted()`
- Membership testing

### 4. List Comprehensions

- Creating lists using comprehensions
- Filtering elements
- Transforming numerical values
- Applying conditional expressions

### 5. Nested Lists

- Working with two-dimensional lists
- Iterating through nested structures
- Flattening nested lists

---

## 🧩 Practical Exercises

Five Python list exercises have been implemented and executed successfully.

| Exercise | Topic | Status |
|----------|-------|--------|
| 01 | Cubes of Odd Numbers | ✅ Completed |
| 02 | Remove Duplicates | ✅ Completed |
| 03 | Find Maximum and Minimum | ✅ Completed |
| 04 | Calculate List Statistics | ✅ Completed |
| 05 | Flatten a Nested List | ✅ Completed |

> The five exercises above are my own implementations in `notebook.ipynb`. My tracked progress on pythoncompiler.io is separate and shown in the badge at the bottom of this README.

### Exercise 01: Cubes of Odd Numbers

```python
numbers = range(1, 11)

cubes = [
    number ** 3
    for number in numbers
    if number % 2 != 0
]

print("Cubes of odd numbers:", cubes)
```

**Output:**

```text
Cubes of odd numbers: [1, 27, 125, 343, 729]
```

### Exercise 02: Remove Duplicates

```python
def remove_duplicates(items):
    unique = []

    for item in items:
        if item not in unique:
            unique.append(item)

    return unique
```

> **Note:** This is an O(n²) approach suitable for learning. For larger inputs, `list(dict.fromkeys(items))` preserves order and runs in O(n).

### Exercise 03: Find Maximum and Minimum

```python
def find_max_min(numbers):
    if not numbers:
        raise ValueError("The list cannot be empty.")

    return max(numbers), min(numbers)
```

### Exercise 04: Calculate List Statistics

```python
def calculate_statistics(numbers):
    if not numbers:
        raise ValueError("The list cannot be empty.")

    total = sum(numbers)

    return {
        "count": len(numbers),
        "total": total,
        "average": total / len(numbers),
        "minimum": min(numbers),
        "maximum": max(numbers)
    }
```

### Exercise 05: Flatten a Nested List

```python
def flatten_nested_list(nested_list):
    return [
        item
        for sublist in nested_list
        for item in sublist
    ]
```

---

## 📁 Project Organisation

The interactive notebook contains practical examples, reusable functions and completed exercises.

The development environment also includes the following Python modules:

```text
python-data-structures-practice/
│
├── README.md
├── notebook.ipynb
│
├── src/
│   ├── __init__.py
│   │
│   ├── lists/
│   │   ├── __init__.py
│   │   ├── basics.py
│   │   ├── slicing_and_indexing.py
│   │   ├── methods_and_sorting.py
│   │   └── comprehensions_and_nested.py
│   │
│   ├── exercises/
│   │   └── __init__.py
│   │
│   └── projects/
│       └── __init__.py
│
└── tests/
    └── __init__.py
```

> ⚠️ **Note:** The separate Python modules were created in the browser-based development environment. They will be added to GitHub in a future update.

---

## 🚀 Getting Started

### Option 1: Run Online

Use the **Run in Python Compiler** badge at the top of this README to open the notebook directly in your browser.

No local Python installation is required.

### Option 2: Run Locally

Clone the repository:

```bash
git clone https://github.com/B2-muhammed/python-data-structures-practice.git
```

Navigate into the project:

```bash
cd python-data-structures-practice
```

Open `notebook.ipynb` using a compatible Jupyter Notebook environment.

---

## 📈 Development Roadmap

### Phase 1: Python Lists

- [x] List basics
- [x] Indexing and slicing
- [x] List methods and sorting
- [x] List comprehensions
- [x] Nested lists
- [x] Five practical exercises
- [ ] Publish individual Python modules
- [ ] Implement automated unit tests

### Phase 2: Additional Data Structures

- [ ] Tuples
- [ ] Sets
- [ ] Dictionaries
- [ ] Stacks and queues

### Phase 3: Data Analysis

- [ ] NumPy
- [ ] Pandas
- [ ] Data cleaning
- [ ] Descriptive statistics
- [ ] Data visualisation

### Phase 4: Machine Learning Foundations

- [ ] Regression
- [ ] Classification
- [ ] Feature engineering
- [ ] Model evaluation

---

## 🎓 Academic Context

This project supports my independent programming practice alongside my **MSc Artificial Intelligence programme at UWE Bristol**.

It is intended to strengthen the programming and analytical foundations needed for advanced study in artificial intelligence, statistical inference and machine learning.

This is an independent learning project and is not presented as an official university assessment.

---

## 🤖 AI Assistance and Academic Integrity

Microsoft Copilot has been used to support:

- Understanding Python concepts.
- Reviewing code examples.
- Troubleshooting programming errors.
- Improving project organisation.
- Preparing technical documentation.

The project emphasises practical experimentation, critical thinking and understanding the underlying programming concepts.

---

## 👤 Author

**Bilal Abdulkadir Muhammed**

IT Support Specialist | Data Analyst | MSc Artificial Intelligence Student

University of the West of England (UWE Bristol) · Adama, Ethiopia

**Links:** [GitHub](https://github.com/B2-muhammed) · [LinkedIn](https://www.linkedin.com/in/bilalabdulkadirmuhammed) · [bilalabdulkadirmuhammed.link](https://bilalabdulkadirmuhammed.link) · [pythoncompiler.io profile](https://pythoncompiler.io/u/bilalmuhammed/)

**Areas of Interest:**

- Artificial Intelligence
- Python Programming
- Data Analysis
- Statistical Inference
- Machine Learning
- Digital Transformation

---

## 📌 Project Status

🚧 **Active Learning Project**

This repository will continue to evolve through additional programming exercises, reusable Python modules, automated tests and practical data analysis projects.

The long-term objective is to develop a structured Python learning portfolio that demonstrates continuous technical and analytical development.

---

⭐ If you find this project useful, consider starring the repository.

[![Python progress on pythoncompiler.io](https://pythoncompiler.io/api/card/bilalmuhammed.svg)](https://pythoncompiler.io/u/bilalmuhammed/)
