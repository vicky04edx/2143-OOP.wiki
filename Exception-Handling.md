# Exception Handling:
- Exception handling in C++ allows a program to detect and handle runtime errors gracefully. This mechanism uses three primary constructs: `try`, `catch`, and `throw`.

## Concepts: 
1. `try` block: Contains the code that might throw an exception.
2. `catch` block: Handles the exception if one is thrown.
3. `throw` statement: Used to signal that an exception has occurred.

## Code example: 
```cpp
#include <iostream>
using namespace std;

void divide(int a, int b) {
    if (b == 0) {
        throw runtime_error("Division by zero error.");
    }
    cout << "Result: " << a / b << endl;
}

int main() {
    try {
        divide(10, 2);  // Successful division
        divide(10, 0);  // Will throw an exception
    } catch (const runtime_error& e) {
        cout << "Caught an exception: " << e.what() << endl;
    }

    cout << "Program continues..." << endl;
    return 0;
}
```

## Why Do We Need Exception Handling in C++?

1. Separation of Code: Traditional error handling mixes error-checking if-else conditions with normal code, making it less readable. In contrast, try/catch blocks keep error handling separate, improving clarity and maintainability.

2. Selective Exception Management: Functions can throw multiple exceptions but choose which to handle. Uncaught exceptions bubble up to the caller, who can also decide whether to catch them. The `throw` keyword indicates which exceptions a function may throw, requiring the caller to manage them.

3. Error Type Grouping: C++ allows both basic types and objects to be thrown as exceptions, enabling the creation of hierarchies and categorization of exceptions through namespaces or classes.

Source:

https://www.geeksforgeeks.org/exception-handling-c/

Code snippet: ChatGPT
