# Method Overloading:
- Method overloading in C++ allows you to create multiple methods with the same name in a class. These methods differ by the number or types of their parameters. The return type does not affect method overloading. This feature lets you perform similar tasks on different types of data or with different numbers of arguments. It provides flexibility and reduces the need for unique method names. 
## Concepts:

1. Same Method Name: All overloaded methods must have the same name.
2. Different Parameters: The methods must differ in the number or types of parameters (argument lists).
3. Return Type: The return type is not considered when overloading. Overloading is determined by the method signature (method name + parameter types).
4. Compile-Time Polymorphism: Overloading is resolved at compile time, where the compiler chooses the appropriate method based on the arguments passed during the function call.

### Syntax:

```cpp
class ClassName {
public:
    // Overloaded methods
    void methodName(int a);
    void methodName(double b);
    void methodName(int a, double b);
};
```

### Code Example:
```cpp
#include <iostream>
using namespace std;

class Printer {
public:
    // Method to print an integer
    void print(int x) {
        cout << "Printing integer: " << x << endl;
    }

    // Method to print a string
    void print(string str) {
        cout << "Printing string: " << str << endl;
    }

    // Method to print a double
    void print(double d) {
        cout << "Printing double: " << d << endl;
    }
};

int main() {
    Printer p;

    // Calling overloaded methods with different parameter types
    p.print(10);           // Calls print(int)
    p.print("Hello");      // Calls print(string)
    p.print(3.14);         // Calls print(double)

    return 0;
}
```

## Overloading with Different Numbers of Parameters
- Method overloading can also be used when methods have the same name but differ in the number of parameters.

### Example: 
```cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    // Overloaded method to add two integers
    int add(int a, int b) {
        return a + b;
    }

    // Overloaded method to add three integers
    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    Calculator calc;

    // Calling overloaded methods with different numbers of arguments
    cout << "Sum of two: " << calc.add(5, 3) << endl;         // Calls add(int, int)
    cout << "Sum of three: " << calc.add(5, 3, 2) << endl;    // Calls add(int, int, int)

    return 0;
}
```
### Method Overloading with Default Arguments
- You can also combine method overloading with default arguments. This allows you to define a method that can accept a varying number of arguments.

```cpp
#include <iostream>
using namespace std;

class Display {
public:
    // Method to display a number (with default argument)
    void show(int x = 0) {
        cout << "Number: " << x << endl;
    }
};

int main() {
    Display d;

    // Calling method with and without argument
    d.show(10);  // Prints: Number: 10
    d.show();    // Prints: Number: 0 (uses default argument)

    return 0;
}
```

## Important points: 
- Method Overloading: Defining multiple methods with the same name but different parameters (number or types).
- Compile-Time Decision: Overloaded methods are resolved at compile-time, based on the method signature.
- Flexibility: Allows you to reuse method names and handle different data types or argument counts without needing multiple method names.

Sources:

https://www.geeksforgeeks.org/function-overloading-c/

https://learn.microsoft.com/en-us/cpp/cpp/function-overloading?view=msvc-170

Code snippet: ChatGPT