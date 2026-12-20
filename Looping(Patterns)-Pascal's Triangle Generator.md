# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
Add Code Here
n = int(input())

row = [1]

for i in range(n):
    print(" " * (n - i - 1), end="")
    for x in row:
        print(x, end=" ")
    print()
    row = [1] + [row[j] + row[j + 1] for j in range(len(row) - 1)] + [1]


## Sample Output
<img width="1317" height="422" alt="image" src="https://github.com/user-attachments/assets/5c97af11-acf7-4d1b-9cd7-40467a9abcde" />



## Result
Thus, the Python program to generate Pascal's Triangle for the number of rows given by the user was written and executed successfully, and the output was verified.

