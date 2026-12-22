# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

```
class cse:
    def mech(self, r):
        area = 3.14 * r * r
        print("Area of the circle:", area)

r = float(input("Enter the radius: "))

obj = cse()
obj.mech(r)
```

## Output
<img width="220" height="97" alt="image" src="https://github.com/user-attachments/assets/bf6173b4-ad05-44c8-9cd0-33cf38ca4db9" />

## Result
# **Classes and Objects in Python: Calculate the Area of a Circle**

## **🎯 Aim**

To write a Python program to calculate the area of a circle using a class named `cse` and a method named `mech`.

## **🧠 Algorithm**

1. Get the radius from the user.
2. Define a class named `cse`.
3. Define a method named `mech`.
4. Calculate the area using the formula \\(Area = \pi \times r^2\\).
5. Create an object of the class.
6. Call the method and display the area.

## **🧾 Program**

```
class cse:    def mech(self, r):        area = 3.14 * r * r        print("Area of the circle:", area)r = float(input("Enter the radius: "))obj = cse()obj.mech(r)
```

## **📌 Output**

```
Enter the radius: 5
Area of the circle: 78.5
```

## **✅ Result**

Thus, the Python program to calculate the area of a circle using classes and objects was successfully executed and the expected output was obtained.
