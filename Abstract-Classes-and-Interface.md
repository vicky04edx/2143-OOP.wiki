# Abstract Classes and Interface

## Abstract Classes

- An abstract class is a type of class that you cannot create directly. 
- It acts as a template for other classes and allows you to define methods that must be completed by those classes. 
- Abstract classes can have both fully developed methods and pure virtual methods, which are methods that do not have an implementation.

### Key Points:

1. Used for creating a common base for related classes.
2. Can have member variables, constructors, and concrete methods.
3. Includes at least one pure virtual method (in C++ is indicated by = 0).

### Code example: 

```cpp
#include <iostream>
using namespace std;

// Abstract class
class Shape {
public:
    virtual void draw() = 0; // Pure virtual function
    virtual ~Shape() {} // Virtual destructor
};
```

## Interfaces

- It defines a contract for classes, outlining a set of methods that these classes must have. 
- In C++, an interface is usually created with a class that includes only pure virtual functions and no member variables.

### Key Points:

- Provides a way to achieve full abstraction.
- Does not include implementations or state (no member variables).
- A class can implement multiple interfaces and makes it flexible.

### Code Example: 
```cpp
#include <iostream>
using namespace std;

// Interface in C++ (class with only pure virtual functions)
class Printable {
public:
    virtual void print() = 0; // Pure virtual function
    virtual ~Printable() {}
};

// Interface
class Saveable {
public:
    virtual void save() = 0; // Pure virtual function
    virtual ~Saveable() {}
};

// Class implementing multiple interfaces
class Document : public Printable, public Saveable {
public:
    void print() override {
        cout << "Printing the document." << endl;
    }

    void save() override {
        cout << "Saving the document." << endl;
    }
};

```

![image](https://github.com/user-attachments/assets/3afbb39e-169a-40df-ab9e-f014b1d7c772)
- Image from: https://www.geeksforgeeks.org/difference-between-abstract-class-and-interface-in-java/ 

|  #  | ABSTRACT CLASS | INTERFACE |
| :-: | ----------- | ---------------------- |
|  1  | Can have both abstract and concrete methods. | All methods are abstract.  |
|  2  | Can include member variables. | Member variables are not allowed.    |
|  3  | A class can inherit only one abstract class.| A class can implement multiple interfaces.  |
|  4  |Used to share behavior among related classes. | Used to enforce a contract. |

Sources: 

https://www.geeksforgeeks.org/pure-virtual-functions-and-abstract-classes/

https://www.tutorialspoint.com/cplusplus/cpp_interfaces.htm

Code snippet: ChatGPT