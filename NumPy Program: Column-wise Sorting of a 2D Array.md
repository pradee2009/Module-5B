# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
os.environ["ORL_NUM_THREADS"]="1"
os.environ["MSL_NUM_THREADS"]="1"

import numpy as np

a = np.array([[3, 2, 1],
              [6, 5, 4],
              [9, 8, 7]])

print("Original Array:")
print(a)

b = np.sort(a, axis=0)

print("Column-wise Sorted Array:")
print(b)
## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/65964e81-fba0-4a5a-9ad9-cb1234669930" />

## Result
Thus, the NumPy program to sort the elements of each column of a 2D array in ascending order using np.sort() with axis=0 was executed successfully.
