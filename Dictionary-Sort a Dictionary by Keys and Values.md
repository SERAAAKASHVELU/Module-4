# 🔤 Dictionary: Sort by Keys and Values

This Python program sorts a dictionary alphabetically by its keys and values.

---

## 🎯 Aim

To write a Python program that sorts a dictionary’s keys and values in alphabetical order.

---

## 🧠 Algorithm

1. Start the program.
2. Define a dictionary with key-value pairs.
3. Sort by keys using `sorted(dictionary.items())`, then convert the result to a dictionary with `dict()`.
4. Sort by values using `sorted(dictionary.items(), key=lambda item: item[1])`, then convert the result to a dictionary with `dict()`.
5. Display the original and sorted dictionaries.
6. End the program.

---

## 🧪 Program
```python
fruits = {
    "banana": "yellow",
    "apple": "red",
    "cherry": "dark red"
}

sorted_by_keys = dict(sorted(fruits.items()))
sorted_by_values = dict(
    sorted(fruits.items(), key=lambda item: item[1])
)

print("Original dictionary:", fruits)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```

## Sample Output
```text
Original dictionary: {'banana': 'yellow', 'apple': 'red', 'cherry': 'dark red'}
Sorted by keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'dark red'}
Sorted by values: {'cherry': 'dark red', 'apple': 'red', 'banana': 'yellow'}
```

## Result

The program successfully sorts the dictionary alphabetically by keys and by values.
