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

## 
Operator Overloading
Overview
Operator overloading in C++ allows you to redefine the way operators work for user-defined types (classes and structures). This enhances code readability and lets objects interact more intuitively, similar to primitive data types.

Key Points
Only certain operators can be overloaded (e.g., +, -, *, /, ==).
Operators like ::, ., .*, and sizeof cannot be overloaded.
Overloaded operators are implemented as member functions or friend functions.
Syntax
cpp
Copy code
ReturnType operatorOperatorSymbol(Arguments) {
    // Implementation
}
Example: Overloading the + Operator
Adding Two Complex Numbers
cpp
Copy code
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
Output:

go
Copy code
Sum of complex numbers: 4.5 + 6.5i
Example: Overloading the == Operator
Comparing Two Points
cpp
Copy code
#include <iostream>
using namespace std;

class Point {
private:
    int x, y;

public:
    // Constructor
    Point(int x = 0, int y = 0) : x(x), y(y) {}

    // Overload the == operator
    bool operator==(const Point& other) {
        return (x == other.x && y == other.y);
    }
};

int main() {
    Point p1(2, 3);
    Point p2(2, 3);
    Point p3(1, 4);

    cout << "p1 == p2: " << (p1 == p2) << endl; // true
    cout << "p1 == p3: " << (p1 == p3) << endl; // false

    return 0;
}
Output:

makefile
Copy code
p1 == p2: 1
p1 == p3: 0
Unary Operator Overloading
Increment Operator
cpp
Copy code
#include <iostream>
using namespace std;

class Counter {
private:
    int count;

public:
    Counter(int c = 0) : count(c) {}

    // Overload the ++ operator (prefix)
    Counter& operator++() {
        ++count;
        return *this;
    }

    // Getter
    int getCount() const {
        return count;
    }
};

int main() {
    Counter counter(5);

    ++counter; // Using overloaded ++ operator
    cout << "Counter: " << counter.getCount() << endl;

    return 0;
}
```
### Binary vs. Unary Operators
- Binary: Operators like `+`, `-`, `*` act on two operands.
- Unary: Operators like `++`, `--` act on a single operand.

Sources:

https://www.geeksforgeeks.org/operator-overloading-cpp/

https://www.programiz.com/cpp-programming/operator-overloading