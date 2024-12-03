# Generics and Templates:
- Templates in C++ are a mechanism for writing generic and reusable code. They allow you to define functions, classes, or data structures that work with any data type without rewriting the same code for different types.

![image](https://github.com/user-attachments/assets/2a38fb7a-5596-4c49-a794-5f27755e1389)

Image from: https://www.geeksforgeeks.org/templates-cpp/

## Concepts:
1. Function Templates: 
- Enable writing a single function that can work with multiple data types.
- The type is specified when the function is called.
2. Class Templates:
- Define a blueprint for a class that can handle any data type.
- Useful for creating generic data structures like stacks, queues, and linked lists.
3. Type Parameters:
- Represent the types that will be substituted during compilation.
- Syntax: `template <typename T>` or `template <class T>`.

## Code Examples:

1. Function Template:
```cpp
#include <iostream>
using namespace std;

// Template for a generic function
template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << "Addition of integers: " << add(3, 5) << endl;    // Works with integers
    cout << "Addition of doubles: " << add(2.5, 3.5) << endl; // Works with doubles
    return 0;
}
```

2. Class Template:
```cpp
#include <iostream>
using namespace std;

// Template for a generic class
template <typename T>
class Box {
private:
    T value;

public:
    Box(T val) : value(val) {}

    void display() const {
        cout << "Value: " << value << endl;
    }
};

int main() {
    Box<int> intBox(10);        // Box for integers
    Box<double> doubleBox(5.5); // Box for doubles

    intBox.display();
    doubleBox.display();
    return 0;
}
```

### Template vs. Generics:

C++ Templates:

- Allow code generation at compile time, creating a unique version for each type used.
- More powerful and flexible compared to other languages like Java or C#.

### Key Benefits of Templates
- Reusability: Write once, use for any data type.
- Type Safety: Ensures type correctness at compile time.
- Performance: Optimized during compilation without runtime overhead.

Sources:

https://www.geeksforgeeks.org/templates-cpp/
