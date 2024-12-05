# Operator overloading:

- Operator overloading in C++ allows you to redefine the way operators work for user-defined types (classes and structures). This enhances code readability and lets objects interact more intuitively, similar to primitive data types.
- Only certain operators can be overloaded (e.g., `+`, `-`, `*`, `/`, `==`).
- Operators like `::`, `.`, `.*`, and `sizeof` cannot be overloaded.
- Overloaded operators are implemented as member functions or friend functions

## Syntax:
```cpp
ReturnType operatorOperatorSymbol(Arguments) {
    // Implementation
}
```

### Code example: Overloading the `+` operator:

```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    double real;
    double imag;

public:
    // Constructor
    Complex(double r = 0.0, double i = 0.0) : real(r), imag(i) {}

    // Overload the + operator
    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }

    // Display function
    void display() const {
        cout << real << " + " << imag << "i" << endl;
    }
};

int main() {
    Complex c1(3.0, 4.0);
    Complex c2(1.5, 2.5);

    Complex c3 = c1 + c2; // Using overloaded + operator

    cout << "Sum of complex numbers: ";
    c3.display();

    return 0;
}
```
### Binary vs. Unary Operators
- Binary: Operators like `+`, `-`, `*` act on two operands.
- Unary: Operators like `++`, `--` act on a single operand.

Sources:

https://www.geeksforgeeks.org/operator-overloading-cpp/

https://www.programiz.com/cpp-programming/operator-overloading