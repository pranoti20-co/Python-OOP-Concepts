# 🚀 Python OOP Concepts

Simple and beginner-friendly explanation of Object-Oriented Programming (OOP) in Python with examples and outputs.

---

# 📘 What is OOP?

OOP (Object-Oriented Programming) is a programming style based on objects and classes.

It helps in:
- Code reusability
- Better organization
- Real-world modeling
- Easier maintenance

---

# 🔹 Main Concepts of OOP

## 1️⃣ Class
A class is a blueprint for creating objects.

### Example
```python
class Student:
    pass
## 2️⃣ Object
An object is an instance of a class.
Example
Python
s1 = Student()
## 3️⃣ Constructor (__init__)
Used to initialize object values automatically.
Example
Python
class Student:
    def __init__(self, name):
        self.name = name

s1 = Student("Pranoti")
print(s1.name)
Output
Python
Pranoti
## 4️⃣ Inheritance
Allows one class to use properties of another class.
Example
Python
class Animal:
    def sound(self):
        print("Animal makes sound")

class Dog(Animal):
    pass

d = Dog()
d.sound()
Output
Python
Animal makes sound
## 5️⃣ Polymorphism
Same method behaves differently.
Example
Python
class Bird:
    def sound(self):
        print("Bird chirps")

class Cat:
    def sound(self):
        print("Cat meows")

b = Bird()
c = Cat()

b.sound()
c.sound()
Output
Python
Bird chirps
Cat meows
