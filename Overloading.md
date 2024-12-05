# Overloading:

- C++ allows you to use the same function name or operator more than once in the same area, which is known as function overloading or operator overloading. 
- An overloaded declaration has the same name as a previously declared one, but it has different arguments and a unique definition (implementation). 
- When you call an overloaded function or operator, the compiler decides which version to use by comparing the types of arguments you provided with the types specified in the definitions. This decision-making process is called overload resolution.

## Types of overloading:
### 1. Method (function) Overloading: You can have multiple definitions for the same function name in the same scope. The definition of the function must differ from each other by the types and/or the number of arguments in the argument list. You cannot overload function declarations that differ only by return type.
#### Code example:
```cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    // Method to add two integers
    int add(int a, int b) {
        return a + b;
    }

    // Overloaded method to add three integers
    int add(int a, int b, int c) {
        return a + b + c;
    }

    // Overloaded method to add two doubles
    double add(double a, double b) {
        return a + b;
    }
};

int main() {
    Calculator calc;

    cout << "Add two integers: " << calc.add(3, 4) << endl;        // Calls add(int, int)
    cout << "Add three integers: " << calc.add(3, 4, 5) << endl;  // Calls add(int, int, int)
    cout << "Add two doubles: " << calc.add(3.2, 4.8) << endl;    // Calls add(double, double)

    return 0;
}
```
### 2. Operator Overloading: Redefining the behavior of operators for user-defined types (e.g., classes, structures).
#### Code example:
```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    double real, imag;

public:
    Complex(double r = 0.0, double i = 0.0) : real(r), imag(i) {}

    // Overload + operator
    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }

    void display() const {
        cout << real << " + " << imag << "i" << endl;
    }
};

int main() {
    Complex c1(1.5, 2.5), c2(3.5, 4.5);

    Complex c3 = c1 + c2; // Overloaded + operator

    cout << "Result of addition: ";
    c3.display();

    return 0;
}
```
Sources:

https://www.tutorialspoint.com/cplusplus/cpp_overloading.htm

https://www.geeksforgeeks.org/function-overloading-c/

Code snippets: ChatGPT

