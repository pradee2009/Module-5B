# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
os.environ["ORL_NUM_THREADS"]="1"
os.environ["MSL_NUM_THREADS"]="1"

import pandas as pd

student_data1 = {
    'Name': ['Anna', 'James'],
    'Age': [20, 21]
}

student_data2 = {
    'Name': ['Peter', 'John'],
    'Age': [22, 23]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df3 = pd.concat([df1, df2], axis=0, ignore_index=True)

print(df3)

## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/38dd2521-e0d3-4e2c-aa39-b0bd4d00aa33" />

## Result
Thus, the Pandas program to join two DataFrames row-wise using pd.concat() with axis=0 was executed successfully.
