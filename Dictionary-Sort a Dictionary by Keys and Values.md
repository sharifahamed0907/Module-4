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
# Define a dictionary with string key-value pairs
sample_dict = {
    'banana': 'yellow',
    'apple': 'red',
    'grape': 'purple',
    'kiwi': 'green'
}

# Sort the dictionary by keys in alphabetical order
sorted_by_keys = dict(sorted(sample_dict.items()))

# Sort the dictionary by values in alphabetical order
sorted_by_values = dict(sorted(sample_dict.items(), key=lambda item: item[1]))

# Display the original and sorted dictionaries
print("Original dictionary:", sample_dict)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```

## Sample Output
```
Original dictionary: {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'kiwi': 'green'}
Sorted by keys: {'apple': 'red', 'banana': 'yellow', 'grape': 'purple', 'kiwi': 'green'}
Sorted by values: {'kiwi': 'green', 'grape': 'purple', 'apple': 'red', 'banana': 'yellow'}
```

## Result
Thus a Python program has been created that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

