# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
items = {
    "c": "Mango",
    "a": "Orange",
    "b": "Apple"
}

sorted_by_keys = dict(sorted(items.items()))
sorted_by_values = dict(sorted(items.items(), key=lambda item: item[1]))

print("Original dictionary:", items)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```
## Sample Output
<img width="1656" height="580" alt="Screenshot 2026-12-20 193407" src="https://github.com/user-attachments/assets/8362adcf-0a28-40a3-8738-5d8bbe195c14" />


## Result
We wrote a Python program that sorts a dictionary's

