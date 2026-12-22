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
my_dict = {'b': 'banana', 'a': 'apple', 'd': 'date', 'c': 'cherry'}

print("Original Dictionary:", my_dict)

# Sort by keys
sorted_keys = dict(sorted(my_dict.items()))

print("Sorted by Keys:", sorted_keys)

# Sort by values
sorted_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

print("Sorted by Values:", sorted_values)
```

## Sample Output
<img width="782" height="196" alt="image" src="https://github.com/user-attachments/assets/f25ea6fb-514f-460c-9543-bb8bec60df33" />

## Result

# **Dictionary – Python Program to Sort a Dictionary by Keys and Values**

## **🎯 Aim**

To write a Python program that sorts a dictionary by keys and values in alphabetical order.

## **🧠 Algorithm**

1. Define a dictionary with key-value pairs.
2. Use `sorted()` to sort the dictionary by keys.
3. Convert the sorted items into a dictionary using `dict()`.
4. Use `lambda` to sort the dictionary by values.
5. Display the original and sorted dictionaries.
6. Stop the program.

## **🧪 Program**

```
my_dict = {'b': 'banana', 'a': 'apple', 'd': 'date', 'c': 'cherry'}print("Original Dictionary:", my_dict)# Sort by keyssorted_keys = dict(sorted(my_dict.items()))print("Sorted by Keys:", sorted_keys)# Sort by valuessorted_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))print("Sorted by Values:", sorted_values)
```

## **📌 Sample Output**

```
Original Dictionary: {'b': 'banana', 'a': 'apple', 'd': 'date', 'c': 'cherry'}

Sorted by Keys: {'a': 'apple', 'b': 'banana', 'c': 'cherry', 'd': 'date'}

Sorted by Values: {'a': 'apple', 'b': 'banana', 'c': 'cherry', 'd': 'date'}
```

## **✅ Result**

Thus, the Python program to sort a dictionary by keys and values in alphabetical order was successfully executed and the expected output was obtained.
