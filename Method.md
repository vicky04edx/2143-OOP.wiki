# Method:

- A method in C++ is a function that belongs to a class and works with the objects of that class. It defines what actions and behaviors the objects can perform. Methods are usually written inside a class and can change the object's data or carry out other related tasks.

## Concepts:
1. Member functions: Functions defined within a class.
2. Static functions: Functions that belong to the class itself and are not associated with any particular object of the class.
3. Const member functions: Methods that do not modify the state of the object.
4. Method Declaration and Definition: The declaration is made inside the class, and the definition (implementation) can either be inside the class or outside of it.

## Code example:
```cpp
class ClassName {
public:
    // Method declaration
    void myMethod();  // Function prototype

    // Constructor
    ClassName(int val) : data(val) {}

private:
    int data;  // An attribute of the class
};
```

## Method Definition Inside the Class
- Methods can be defined inside the class, which is common for small, simple methods.

```cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    // Method to add two numbers
    int add(int a, int b) {
        return a + b;
    }
};

int main() {
    Calculator calc;  // Create an object of Calculator
    cout << "Sum: " << calc.add(5, 3) << endl;  // Call the method on the object
    return 0;
}
```
## Method Definition Outside the Class
-You can also define the method outside the class using the scope resolution operator (`::`).
```cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    int add(int a, int b);  // Method declaration
};

// Method definition outside the class
int Calculator::add(int a, int b) {
    return a + b;
}

int main() {
    Calculator calc;
    cout << "Sum: " << calc.add(7, 2) << endl;
    return 0;
}
```

Sources:

https://www.codecademy.com/resources/docs/cpp/methods