# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the area of a circle using the radius entered by the user. The program uses a class named `cse` and a method named `mech`.

## 🧠 Algorithm
1. Get the circle’s radius from the user.
2. Define a class named `cse`.
3. Inside the class, define the method `mech` to calculate the area using `Area = π × radius²`.
4. Create an object of the class and call the method with the radius.
5. Display the area.

## 🧾 Program
```python
import math

class cse:
    def mech(self, radius):
        return math.pi * radius ** 2


radius = float(input("Enter the radius of the circle: "))

circle = cse()
area = circle.mech(radius)

print("Area of the circle:", area)
```

## Output
```text
Enter the radius of the circle: 5
Area of the circle: 78.53981633974483
```

## Result
The program calculates and displays the area of a circle using the radius entered by the user.
