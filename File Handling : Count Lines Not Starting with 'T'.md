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

with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1

print("Number of lines not starting with T:", count)
```

## Output
<img width="182" height="120" alt="image" src="https://github.com/user-attachments/assets/0b10ba8c-2ce8-4071-ba31-83098697b684" /><bar>
   <img width="376" height="65" alt="image" src="https://github.com/user-attachments/assets/e3ccabfe-8f4f-4cde-977e-620117f15f3e" />


## Result
# **File Handling in Python: Count Lines Not Starting with 'T'**

## **🎯 Aim**

To write a Python program that counts the number of lines in a text file `story.txt` that do not start with the alphabet `'T'`.

## **🧠 Algorithm**

1. Open the file `story.txt` in read mode.
2. Initialize the counter `count = 0`.
3. Read each line using a `for` loop.
4. Check whether the line does not start with `'T'`.
5. If true, increment the counter.
6. Print the total number of lines.

## **🧾 Program**

```
count = 0with open("story.txt", "r") as file:    for line in file:        if not line.startswith('T'):            count += 1print("Number of lines not starting with T:", count)
```

## **📌 Output**

Assume `story.txt` contains:

```
The sun is shining.
A beautiful day.
This is a story.
Once upon a time.
The end.
```

Output:

```
Number of lines not starting with T: 2
```

## **✅ Result**

Thus, the Python program to count the number of lines that do not start with the letter `'T'` in a text file was successfully executed.
