<img width="1377" height="461" alt="image" src="https://github.com/user-attachments/assets/ed980a93-b1db-487d-8d9c-2766d4e80d87" /># Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```
list1 = [10, 20, 30]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

## Output
<img width="1308" height="475" alt="Screenshot 2026-12-20 193714" src="https://github.com/user-attachments/assets/02a3e794-6a69-4d94-9205-83facc004ee0" />


## Result
We wrote  a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

