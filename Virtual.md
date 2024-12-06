# Virtual:
- In C++, the virtual keyword is used to enable runtime polymorphism in object-oriented programming. It allows methods in a base class to be overridden by derived classes, ensuring that the correct method is called for an object, even if it is referenced through a base class pointer or reference.

## Key Features of virtual in C++

1. Virtual Functions:
- A function declared with the virtual keyword in a base class can be overridden in a derived class. The decision of which function to call is made at runtime (dynamic binding).

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual void display() {
        cout << "Display from Base class" << endl;
    }
};

class Derived : public Base {
public:
    void display() override {  // Overriding
        cout << "Display from Derived class" << endl;
    }
};

int main() {
    Base* obj = new Derived();
    obj->display(); // Calls Derived::display() because of virtual
    delete obj;
    return 0;
}
```

2. Virtual Destructors:
Ensure proper cleanup when deleting an object through a base class pointer.
```cpp
class Base {
public:
    virtual ~Base() {
        cout << "Base destructor called" << endl;
    }
};

class Derived : public Base {
public:
    ~Derived() {
        cout << "Derived destructor called" << endl;
    }
};

int main() {
    Base* obj = new Derived();
    delete obj; // Calls both Derived and Base destructors
    return 0;
}
```
3. Pure Virtual Functions and Abstract Classes:
- Declaring a virtual function with = 0 makes it pure virtual, turning the class into an abstract class. Derived classes must implement the function.
```cpp
class AbstractBase {
public:
    virtual void display() = 0; // Pure virtual
};

class ConcreteClass : public AbstractBase {
public:
    void display() override {
        cout << "Implemented in ConcreteClass" << endl;
    }
};
```

Sources:

https://www.geeksforgeeks.org/virtual-function-cpp/

https://learn.microsoft.com/en-us/cpp/cpp/virtual-functions?view=msvc-170