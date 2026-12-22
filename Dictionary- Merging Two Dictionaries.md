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
def merge(dict1, dict2):
    merged = {**dict1, **dict2}
    return merged

dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

result = merge(dict1, dict2)

print("Merged Dictionary:", result)
```

## Output
<img width="620" height="32" alt="image" src="https://github.com/user-attachments/assets/fc607764-04a2-49b6-afee-c236dc86b6cd" />

## Result
# **Dictionary Operations in Python: Merging Two Dictionaries**

## **🎯 Aim**

To write a Python program that merges two dictionaries and combines their key-value pairs.

## **🧠 Algorithm**

1. Define two dictionaries `dict1` and `dict2`.
2. Define a function named `merge()`.
3. Use the `**` unpacking operator to merge both dictionaries.
4. If duplicate keys exist, the second dictionary value will overwrite the first.
5. Call the function and print the merged dictionary.

## **🧾 Program**

```
def merge(dict1, dict2):    merged = {**dict1, **dict2}    return mergeddict1 = {'a': 10, 'b': 20}dict2 = {'c': 30, 'd': 40}result = merge(dict1, dict2)print("Merged Dictionary:", result)
```

## **📌 Output**

```
Merged Dictionary: {'a': 10, 'b': 20, 'c': 30, 'd': 40}
```

## **✅ Result**

Thus, the Python program to merge two dictionaries using the `**` unpacking operator was successfully executed and the expected output was obtained.
