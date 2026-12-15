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
```
n = int(input("Enter the number of rows: "))
for i in range(n):
    for j in range(n - i - 1):
        print(" ", end=" ")

    for k in range(i + 1):
        num = 1
        for x in range(k):
            num = num * (i - x) // (x + 1)

        print(num, end="   ")

    print()
```

## Sample Output


<img width="615" height="202" alt="image" src="https://github.com/user-attachments/assets/3cf1fe8a-ff33-4238-b18c-e804d912c967" />

## Result

