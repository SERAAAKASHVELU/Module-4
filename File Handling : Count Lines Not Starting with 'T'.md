# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the lines in `story.txt` that do not start with the letter `'T'`.

## 🧠 Algorithm
1. Open `story.txt` in read mode.
2. Initialize a counter named `count` to `0`.
3. Go through each line in the file:
   - Check whether the line does not start with `'T'`.
   - If it does not, increase `count` by `1`.
4. Print the final count.

## 🧾 Program
```python
count = 0

with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith("T"):
            count += 1

print("Number of lines not starting with 'T':", count)
```

## Output
```text
Number of lines not starting with 'T': 3
```

*The count may differ depending on the contents of `story.txt`.*

## Result
The program reads `story.txt` and prints how many lines do not start with the uppercase letter `'T'`.
