# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
os.environ["ORL_NUM_THREADS"]="1"
os.environ["MSL_NUM_THREADS"]="1"

import pandas as pd
import numpy as np

exam_data = {
    'name': ['Anna', 'James', 'Peter', 'John'],
    'score': [12.5, 9, 16.5, 12],
    'attempts': [1, 3, 2, 3],
    'qualify': ['yes', 'no', 'yes', 'yes']
}

labels = ['a', 'b', 'c', 'd']

df = pd.DataFrame(exam_data, index=labels)

print(df)

## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d5d3eebb-6c8b-4866-8bd7-1bce6f1fd47b" />

## Result
Thus, the Pandas program to create and display a DataFrame from a dictionary with custom index labels was executed successfully.
