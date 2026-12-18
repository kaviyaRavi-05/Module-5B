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
```program
import numpy as np
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))
elements = []
for i in range(rows):
    row = list(map(int, input(f"Enter row {i + 1} elements (space-separated): ").split()))
    elements.append(row)
arr = np.array(elements)
sorted_arr = np.sort(arr, axis=0)
print("Original 2D Array:")
print(arr)
print("\nColumn-wise Sorted 2D Array:")
print(sorted_arr)
```

## Output

<img width="646" height="471" alt="Screenshot 2026-12-18 223724" src="https://github.com/user-attachments/assets/23260eea-8f75-4da3-883c-a674bfd50a37" />


## Result
The NumPy program successfully accepts a 2D array from the user and sorts each column in ascending order using np.sort() with axis=0
