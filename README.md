<p align="center">
  <img src="https://www.python.org/static/community_logos/python-logo-generic.svg" alt="Python" width="280">
</p>

<h1 align="center">Python for AI/ML Foundations</h1>

<p align="center">
  <b>A focused practice repository to strengthen intermediate & advanced Python skills</b><br>
  Required for Artificial Intelligence and Machine Learning development
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Level-Intermediate%20to%20Advanced-orange" alt="Level">
  <img src="https://img.shields.io/badge/Focus-AI%2FML%20Ready-success" alt="Focus">
  <img src="https://img.shields.io/badge/Step-02%20of%2005-blueviolet" alt="Step">
</p>

---

### 📚 Recommended Learning Path

Follow this exact sequence for the best results:

| Step | Repository | Focus |
|:----:|------------|-------|
| 01 | [Python Essentials](https://github.com/shivamkumar98017/Python-Essential) | Core Python fundamentals |
| **02** | **[Python for AI/ML Foundations](https://github.com/shivamkumar98017/py-aiml-foundations)** ← **You are here** | Intermediate + Advanced Python |
| 03 | [SQL Practice](https://github.com/shivamkumar98017/SQL) | Analytical SQL queries |
| 04 | [NumPy Playground](https://github.com/shivamkumar98017/numpy-playground) | Numerical computing with NumPy |
| 05 | [Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice) | Data Analysis & Exploratory Data Analysis |

> Complete **Python Essentials** first, then finish this repository before moving to SQL.

> **Note:** Some concepts that are intentionally not covered in this repository are explained in detail in the next repositories of this learning series. Follow the Recommended Learning Path above so you don’t have to re-learn the same topics.

---

## Overview

Modern machine learning workflows rely heavily on clean, efficient, and idiomatic Python. This repository concentrates on the language features most frequently used in:

- Data preprocessing
- Feature engineering
- Writing production-ready and interview-ready Python code

The material emphasizes **readable, performant, and Pythonic solutions** rather than just syntax.

---

## Learning Objectives

After completing this repository, a learner will be able to:

- Work confidently with dictionaries, tuples, and sets
- Write concise and efficient code using list comprehensions
- Apply functional programming tools (`map`, `filter`, `lambda`) and higher-order functions
- Understand and implement Object-Oriented Programming (classes, objects, methods)
- Handle errors gracefully using `try-except`
- Perform file handling (text & CSV) — essential for real-world data work
- Solve common Python interview problems with clean, readable solutions
- Apply concepts through practice notebooks and case studies

---

## Topics Covered

| Topic | Description |
|-------|-------------|
| **Dictionaries** | Key-value operations, methods, nested structures |
| **Tuples** | Immutable sequences and practical use cases |
| **Sets** | Unique elements, set operations (union, intersection, difference) |
| **Object-Oriented Programming (OOP)** | Classes, objects, `__init__`, methods (Part 1 & Part 2) |
| **Error Handling** | `try-except`, specific exceptions, graceful error recovery |
| **Lambda, Map & Filter** | Anonymous functions and functional tools |
| **File Handling & CSV** | Reading/writing text files and CSV data |
| **Functional Programming & HOF** | Higher-order functions and pure functional style |
| **List Comprehensions** | Writing clean, efficient, and Pythonic code (Part 1 & Part 2) |
| **Case Studies** | Practical applications of OOP concepts |
| **Interview Practice** | Commonly asked Python problems in technical interviews |
| **Practice Notebooks** | Hands-on exercises to reinforce concepts |

---

## Recommended Order

1. `01_DICTIONARY.ipynb`
2. `02_Tuples.ipynb`
3. `03_Practice_0_1.ipynb`
4. `04_Set.ipynb`
5. `05_Practice_0_2.ipynb`
6. `06_Oop_0.1_ipynb`
7. `07_Mini_Case_Study_0.1.ipynb`
8. `08_Oop_0_2.ipynb`
9. `09_Error_Handling.ipynb`
10. `10_Case_Study_0.2.ipynb`
11. `11_Lamda_functions,Map,Filter.ipynb`
12. `12_File_Handling_using_Python,Csv.ipynb`
13. `13_FUNCTIONAL_PROGRAMMING,HOF.ipynb`
14. `14_LIST_COMPREHENSION_0.1.ipynb`
15. `15_LIST_COMPREHENSION_0_2.ipynb`
16. `16_INTERVIEW_LEVEL_QUESTIONS (5).ipynb`

---

## How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/shivamkumar98017/py-aiml-foundations.git
   cd py-aiml-foundations
   ```
2. Open the notebooks in Jupyter Notebook or Google Colab.
3. Work through the notebooks in the recommended order.
4. Pay special attention to **list comprehensions**, **functional programming**, **OOP**, **error handling**, and **file handling** — these appear frequently in real ML codebases and interviews.
5. Attempt the interview questions and practice notebooks independently before reviewing solutions.

---

## Prerequisites

- Solid understanding of basic Python (variables, data types, loops, functions)
- Familiarity with lists and basic dictionary usage

> Recommended: Complete **[Python Essentials](https://github.com/shivamkumar98017/Python-Essential)** first.

---

## Tech Stack

- **Python 3**
- **Jupyter Notebook / Google Colab**

---

## Why This Repository Matters

Many students jump to libraries without strengthening core Python. This repository deliberately focuses on the **language skills that actually appear in ML code and technical interviews**.

It demonstrates:
- Intentional practice of intermediate Python concepts
- Awareness of interview expectations
- Ability to write clean, modern Python
- Application of OOP through practical case studies
- Real-world skills like file handling and error handling

---

## Learning Map

```mermaid
flowchart TD
 A["Core Python & Collections"] --> B["Strings & Iteration"]
 B --> C["Functions & Problem Solving"]
 C --> D["Comprehensions & Functional Tools"]
 D --> E["OOP"]
 E --> F["Error Handling"]
 F --> G["File Handling"]
 G --> H["Interview-Style Practice"]
```

## What I Practised & Learned

I used interview-style problems to practise choosing an approach rather than relying on one familiar technique. In the missing-number problem, I implemented both a search-based solution and a mathematical-sum solution. For Two Sum, I used a dictionary to remember previously seen values and look up the complement needed to reach the target. I also worked through palindrome and anagram checks, first-unique-character detection, merging sorted arrays, array rotation, and prefix sums for range-sum queries.

**What I understood:** Different solutions can produce the same answer but have different trade-offs. The missing-number example helped me compare a direct scan with the expected-sum idea. Two Sum showed how a dictionary can replace repeatedly searching the earlier part of a list. Prefix sums showed a similar shift in thinking: do some work once, then answer each range query using two prefix values.

**What challenged me:** Keeping track of edge cases and the exact problem definition. For string problems, case, spaces, punctuation, and repeated characters change what counts as a match. For array problems, indexes, empty sections, ties, and leftover elements matter. I am learning to test more than the sample input and to explain why an approach works, not just show its output.

## Author

**Shivam Kumar**  
AI/ML Engineer • Cybersecurity Enthusiast  
Motihari, Bihar

[GitHub](https://github.com/shivamkumar98017) • [Instagram](https://www.instagram.com/shivamkumar98017/) • [LinkedIn](https://www.linkedin.com/in/shivam-kumar-b24677431/) • [X](https://x.com/shivamk344007) • [Email](mailto:shivamk34442@gmail.com)


## Practice Method

A useful way to work through this repository:

1. Run every notebook from top to bottom.
2. Rewrite key examples without copying the original cell.
3. Test functions with valid, invalid, empty, and boundary-case inputs.
4. For OOP and case studies, identify the responsibility of each class and method.
5. Practise file handling with small local text and CSV files.

### What to Focus On

- Choosing the right Python data structure
- Writing reusable functions and readable comprehensions
- Understanding object state, constructors, and methods
- Handling expected errors without hiding unrelated bugs
- Reading and writing files safely

### Continue Learning

Use these companion repositories for the next stages: [SQL](https://github.com/shivamkumar98017/SQL), [NumPy Playground](https://github.com/shivamkumar98017/numpy-playground), and [Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice).
