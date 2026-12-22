# CUS 715 – Programming Assignment 1: Algorithms

A Jupyter notebook ([pa1_algorithms.ipynb](pa1_algorithms.ipynb)) implementing and analyzing foundational algorithms in Python, with tests and written complexity analysis.

## Contents

| Part | Topic | What it does |
|------|-------|--------------|
| A1 | Student Performance Analyzer | Computes count, min, max, average, median, pass/fail counts (pass ≥ 70) for a list of scores |
| A2 | Duplicate removal | Order-preserving de-duplication, list-based (O(n²)) vs. set-based (O(n)) |
| B1 | Linear search | Returns first index of a target, or -1 |
| B2 | Binary search | Iterative binary search on a sorted list |
| C1 | Selection sort | Hand-written O(n²) sort |
| D1 | Word-frequency analyzer | Counts word occurrences in text using a dictionary (uses `sample_text.txt`) |
| E | Complexity summary | Best/worst-case time and space for each algorithm |
| F | AI engineering connection | Reflection on why algorithm choice matters |

Each task includes `assert`-based tests and analysis questions. An AI-use disclosure is at the end of the notebook.

## Running

```bash
pip install jupyter
jupyter notebook pa1_algorithms.ipynb
```

Run all cells top to bottom; the assertions confirm each function works.
