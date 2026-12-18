# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
```program
import numpy as np
x = np.array([10, 4, 25, 8, 15])
y = np.array([6, 4, 30, 8, 12])
greater = x > y
equal = x == y
indices = np.where(x >= y)[0]
print("Array x:", x)
print("Array y:", y)
print("x > y:", greater)
print("x == y:", equal)
print("Indices where x >= y:", indices)
```

## Output

<img width="661" height="427" alt="Screenshot 2026-12-18 224017" src="https://github.com/user-attachments/assets/6f683037-95c1-4e68-aa1e-4f7e63bf82ec" />


## Result
The NumPy program successfully compares arrays x and y using boolean indexing and finds the indices where elements of x are greater than or equal to the corresponding elements of y using np.where()
