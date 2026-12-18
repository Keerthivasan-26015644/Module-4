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
d = {'c': 'banana', 'a': 'apple', 'b': 'cherry'}

key_sort = dict(sorted(d.items()))

value_sort = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original Dictionary:", d)
print("Sorted by Keys:", key_sort)
print("Sorted by Values:", value_sort)
```
## Sample Output

<img width="861" height="102" alt="image" src="https://github.com/user-attachments/assets/b62c6eee-42e4-49d4-ba88-e84d6afd5088" />

## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
