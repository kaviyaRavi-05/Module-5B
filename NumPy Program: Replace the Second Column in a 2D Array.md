# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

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
new_col = np.array(list(map(int, input(f"Enter {rows} elements for the new column (space-separated): ").split())))
deleted_arr = np.delete(arr, 1, axis=1)
updated_arr = np.insert(deleted_arr, 1, new_col, axis=1)
print("Original 2D Array:")
print(arr)
print("\nUpdated 2D Array (after replacing column 2):")
print(updated_arr)
```

## Output

<img width="657" height="462" alt="Screenshot 2026-12-18 224538" src="https://github.com/user-attachments/assets/1cc3a5fc-c953-42e9-9e40-21ec65caf81c" />


## Result
The NumPy program successfully deletes the second column (index 1) from the 2D array using np.delete() and inserts the new column at the same position using np.insert().
