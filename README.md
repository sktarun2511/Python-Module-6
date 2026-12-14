# Student Name: TARUN K

**Registration Number:** 212226040562

## 1. Python OOP: Abstract Class and Method Example

### 🎯 Aim
To define an abstract class `Shape` with an abstract `calculate_area()` method and implement it in `Rectangle` and `Circle` subclasses.

### 🧠 Algorithm
1. Import `ABC` and `abstractmethod` from the `abc` module.
2. Define `Shape` as an abstract base class with an abstract `calculate_area()` method.
3. Implement `calculate_area()` in `Rectangle` and `Circle` using their dimensions.
4. Create both objects and print their calculated areas.

### 💻 Program
```python
from abc import ABC, abstractmethod
import math

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    def __init__(self, length=10, breadth=5):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth

class Circle(Shape):
    def __init__(self, radius=7):
        self.radius = radius

    def calculate_area(self):
        return math.pi * self.radius ** 2

rectangle = Rectangle()
circle = Circle()

print("Rectangle area:", rectangle.calculate_area())
print(f"Circle area: {circle.calculate_area():.2f}")
```

### Output
```text
Rectangle area: 50
Circle area: 153.94
```

### Result
The abstract method is implemented by both subclasses, which calculate and display their respective areas.

## 2. Python OOP: Encapsulation with Private Members

### 🎯 Aim
To demonstrate encapsulation by defining a `Rectangle` class with private attributes `__length` and `__breadth`, and accessing them within the class.

### 🧠 Algorithm
1. Define a `Rectangle` class.
2. Initialize the private length and breadth attributes in the constructor.
3. Add a class method that prints those private attributes from inside the class.
4. Create an object and call the method.

### 💻 Program
```python
class Rectangle:
    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth

    def display_dimensions(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

rectangle = Rectangle(10, 5)
rectangle.display_dimensions()
```

### Output
```text
Length: 10
Breadth: 5
```

### Result
The program stores the dimensions as name-mangled private attributes and displays them through a method inside the class.

## 3. Method Overriding: Fish and Shark Inheritance

### 🎯 Aim
To demonstrate inheritance and method overriding with a `Fish` parent class and a `Shark` subclass.

### 🧠 Algorithm
1. Define `Fish` with a `type()` method that prints `fish`.
2. Define `Shark` as a subclass of `Fish` and override `type()` to print `shark`.
3. Create one object of each class.
4. Iterate over both objects and call their `type()` methods.

### 💻 Program
```python
class Fish:
    def type(self):
        print("fish")

class Shark(Fish):
    def type(self):
        print("shark")

obj_goldfish = Fish()
obj_hammerhead = Shark()

for obj in (obj_goldfish, obj_hammerhead):
    obj.type()
```

### Output
```text
fish
shark
```

### Result
The `Shark` subclass overrides the inherited method, and each object's method call displays its class-specific output.

## 4. Python OOP: Operator Overloading for Less Than (`<`)

### 🎯 Aim
To demonstrate operator overloading by defining the behavior of `<` for objects of a custom class.

### 🧠 Algorithm
1. Define class `A` and initialize each object with a value.
2. Implement `__lt__()` to compare the values and return a descriptive result.
3. Create two objects with different values.
4. Apply `<` and print the returned result.

### 💻 Program
```python
class A:
    def __init__(self, value):
        self.a = value

    def __lt__(self, other):
        if self.a < other.a:
            return "ob1 is less than ob2"
        return "ob2 is less than or equal to ob1"

ob1 = A(2)
ob2 = A(5)
print(ob1 < ob2)
```

### Output
```text
ob1 is less than ob2
```

### Result
The `<` operator invokes the custom `__lt__()` method and displays the comparison result.

## 5. Python OOP: Polymorphism with Classes

### 🎯 Aim
To demonstrate polymorphism by calling common `type()` and `color()` methods on `Beans` and `Mango` objects.

### 🧠 Algorithm
1. Define `Beans` with methods that report its type and color.
2. Define `Mango` with the same method names but its own values.
3. Define a generic function that calls both methods on any supplied object.
4. Create each object and pass it to the function.

### 💻 Program
```python
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")

class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")

def func(obj):
    obj.type()
    obj.color()

func(Beans())
func(Mango())
```

### Output
```text
Vegetable
Green
Fruit
Yellow
```

### Result
The same generic function works with both classes, demonstrating polymorphic method calls.