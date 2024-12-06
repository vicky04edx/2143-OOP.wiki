# Concrete Class:
- A concrete class in object-oriented programming (OOP) is a class that provides complete implementations for all its methods, unlike an abstract class or an interface. Concrete classes can be instantiated to create objects.

## Characteristics:
- Complete Implementation: All methods in a concrete class are fully implemented.
- Can Be Instantiated: Unlike abstract classes or interfaces, objects of a concrete class can be directly created.
- Used in Inheritance: Concrete classes can act as base classes for other classes or stand-alone classes.

# Code Example:
```cpp
#include <iostream>
using namespace std;

// Abstract class
class Shape {
public:
    virtual void draw() = 0; // Pure virtual function
};

// Concrete class
class Circle : public Shape {
public:
    void draw() override { // Full implementation
        cout << "Drawing a Circle" << endl;
    }
};

// Another concrete class
class Rectangle : public Shape {
public:
    void draw() override { // Full implementation
        cout << "Drawing a Rectangle" << endl;
    }
};

int main() {
    Shape* shape1 = new Circle();
    Shape* shape2 = new Rectangle();

    shape1->draw(); // Calls Circle's draw method
    shape2->draw(); // Calls Rectangle's draw method

    delete shape1;
    delete shape2;
    return 0;
}
```
## When to use it:
- Full implementation of methods is possible.
- The class does not need to serve as a base class for polymorphism.
- Specific, non-generic behavior is required.

Sources:

https://medium.com/@pranjalmittal/concrete-classes-vs-abstract-classes-in-c-dae17fb24bb9

Code snippets: ChatGPT