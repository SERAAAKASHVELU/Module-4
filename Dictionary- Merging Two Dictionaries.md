## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges two dictionaries and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries, `dict1` and `dict2`, with some key-value pairs.
2. Define a function `merge()` that combines the dictionaries using the `**` unpacking operator.
   - If a key appears in both dictionaries, the value from `dict2` overwrites the value from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```python
dict1 = {"name": "Alex", "age": 16}
dict2 = {"age": 17, "city": "Seattle"}

def merge(dict1, dict2):
    return {**dict1, **dict2}

result = merge(dict1, dict2)
print("Merged dictionary:", result)
```

## Output
```text
Merged dictionary: {'name': 'Alex', 'age': 17, 'city': 'Seattle'}
```

## Result
The program merges the two dictionaries. When a key appears in both, the value from `dict2` is used.
