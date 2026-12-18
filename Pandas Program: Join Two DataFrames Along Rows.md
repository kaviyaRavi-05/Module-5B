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
```program
import pandas as pd
student_data1 = pd.DataFrame({
    "student_id": ["S1", "S2", "S3", "S4"],
    "name": ["Alice", "Bob", "Charlie", "David"],
    "marks": [85, 90, 78, 92],
})
student_data2 = pd.DataFrame({
    "student_id": ["S5", "S6", "S7", "S8"],
    "name": ["Eva", "Frank", "Grace", "Hannah"],
    "marks": [88, 76, 95, 81],
})
combined_df = pd.concat([student_data1, student_data2], axis=0, ignore_index=True)
print(combined_df)
```

## Output

<img width="497" height="447" alt="Screenshot 2026-12-18 225609" src="https://github.com/user-attachments/assets/108fd4c0-83b1-4c8b-a923-a283cc0053ed" />


## Result
The Pandas program successfully joins student_data1 and student_data2 along rows using pd.concat() with axis=0 and displays the combined DataFrame
