# Memory Management:

- Memory management in C++ is about controlling how memory is used while a program runs. It is important to prevent memory leaks, which happen when unused memory is not released, and to ensure efficient use of resources. In C++, the developer is responsible for managing memory manually. This means they must allocate (set aside) and deallocate (free up) memory themselves.

- Unlike some other programming languages, C++ does not have automatic garbage collection. Instead, it relies on pointers and uses the new and delete operators for managing dynamic memory.

## Concepts:
### 1. Pointers:

- Pointers are variables that store the memory address of another variable.
Used for dynamic memory allocation, referencing arrays, and for managing objects dynamically.

### Code example:
```cpp
#include <iostream>
using namespace std;

int main() {
    int *ptr;       // Declare a pointer to an integer
    int num = 10;   // Normal integer variable
    ptr = &num;     // Assign the address of num to ptr

    // Accessing value via pointer
    cout << "Value of num: " << *ptr << endl;  // Output: 10
    cout << "Address of num: " << ptr << endl;  // Output: address of num

    return 0;
}
```
### 2. Dynamic Memory Allocation:
- Memory is allocated during runtime using the new keyword.
Once the memory is no longer needed, it must be deallocated using the delete keyword.

### Code Example:
```cpp
#include <iostream>
using namespace std;

int main() {
    int *ptr = new int; // Dynamically allocate memory for an integer
    *ptr = 20;          // Assign value to the allocated memory

    cout << "Dynamically allocated value: " << *ptr << endl;  // Output: 20

    delete ptr; // Deallocate memory when no longer needed
    return 0;
}
```
### 3. Garbage Collection:
- C++ does not have automatic garbage collection.
- The programmer is responsible for releasing memory that is no longer needed, often using delete for dynamically allocated memory.
- Failure to free memory results in memory leaks.

### 4. Memory Leaks:
- Occurs when dynamically allocated memory is not properly freed.
Can result in the exhaustion of memory resources over time.

Sources:

https://www.programiz.com/cpp-programming/pointers

https://www.javatpoint.com/cpp-memory-management

https://www.geeksforgeeks.org/what-is-memory-leak-how-can-we-avoid/