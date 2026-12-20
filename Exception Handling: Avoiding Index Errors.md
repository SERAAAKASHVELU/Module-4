# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an `IndexError` when trying to access an element beyond a list’s range.

## 🧠 Algorithm
1. Define a list named `list1` with integer elements.
2. Use a `try-except` block:
   - In the `try` block, attempt to access an out-of-range index, such as `list1[5]`.
   - In the `except` block, catch the `IndexError` and print `"You're out of list range"`.
3. Print the result of the access if it succeeds.

## 🧾 Program
```python
list1 = [10, 20, 30]

try:
    print("Element:", list1[5])
except IndexError:
    print("You're out of list range")
```

## Output
```text
You're out of list range
```

## Result
The program catches the `IndexError` and prints a custom message when the requested list index is out of range.
