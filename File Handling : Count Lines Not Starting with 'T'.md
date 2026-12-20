# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
count = 0

try:
    with open("story.txt", "r") as file:
        for line in file:
            if not line.startswith("T"):
                count += 1

    print(count)

except FileNotFoundError:
    print("Could not find story.txt. Put it in the program's folder.")
```

## Output
<img width="1638" height="552" alt="Screenshot 2026-12-20 194229" src="https://github.com/user-attachments/assets/e434d119-beaa-4621-8526-3509ff888de8" />


## Result
We wrote  a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.


