## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```python
def merge(dict1, dict2):
    res = {**dict1, **dict2}
    return res

dict1 = {'a': 10, 'b': 8}
dict2 = {'d': 6, 'c': 4}

dict3 = merge(dict1, dict2)
print("Merged dictionary:", dict3)
```

## Output
```text
Merged dictionary: {'a': 10, 'b': 8, 'd': 6, 'c': 4}
```

## Result
Thus, the Python program that merges two dictionaries and combines their key-value pairs using the `**` unpacking operator has been executed successfully, and the output was verified.

   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪 Program
```python
my_dict = {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'orange': 'orange'}

sorted_by_keys = dict(sorted(my_dict.items()))
sorted_by_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

print("Original Dictionary:", my_dict)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
```

## Sample Output
```text
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'orange': 'orange'}
Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'grape': 'purple', 'orange': 'orange'}
Sorted by Values: {'orange': 'orange', 'grape': 'purple', 'apple': 'red', 'banana': 'yellow'}
```

## Result
Thus, the Python program that sorts a dictionary alphabetically by its keys and values using the `sorted()` and `dict()` functions has been executed successfully, and the output was verified.
