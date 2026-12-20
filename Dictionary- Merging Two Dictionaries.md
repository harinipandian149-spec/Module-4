## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
dict1 = {"name": "Asha", "age": 20}
dict2 = {"city": "Chennai", "age": 21}


def merge():
    return {**dict1, **dict2}


print(merge())
```

## Output
<img width="1461" height="475" alt="Screenshot 2026-12-20 193204" src="https://github.com/user-attachments/assets/5b2473e3-cd32-47cf-8dc9-21e8ee09cff1" /> 


## Result
We wrote  a Python program that merges **two dictionaries** and combines their key-value pairs.

