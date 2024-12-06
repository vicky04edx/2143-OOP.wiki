# Static (Methods and Variables)
- The static keyword has different meanings when used with different types. We can use static keywords with:
     - Static Variables: Variables in a function, Variables in a class
     - Static Members of Class: Class objects and Functions in a class. Let us now look at each one of these uses of static in detail.

## 1. Static Variables
- Retain their value between function calls.
- Shared across all objects of a class when used in a class context.
- Stored in the data segment of the memory, not in the stack.

```cpp
#include <iostream>
using namespace std;

void counter() {
    static int count = 0; // Static variable retains its value
    count++;
    cout << "Count: " << count << endl;
}

int main() {
    counter();
    counter();
    counter();
    return 0;
}
```
## 2. Static Members in a Class
- Declared using the static keyword inside a class.
- Shared among all instances of the class.
- Must be defined and initialized outside the class.
```cpp
#include <iostream>
using namespace std;

class Example {
public:
    static int sharedValue; // Declaration of static member

    static void printValue() { // Static method
        cout << "Shared Value: " << sharedValue << endl;
    }
};

// Definition and initialization of static member
int Example::sharedValue = 42;

int main() {
    Example::printValue();

    Example::sharedValue = 100; // Modify static member
    Example::printValue();

    return 0;
}
```
## 3. Static Member Functions
- Declared with the static keyword.
- Can be called using the class name directly.
- Cannot access non-static data members or functions of the class.

```cpp
class Math {
public:
    static int square(int x) {
        return x * x;
    }
};

int main() {
    cout << "Square of 5: " << Math::square(5) << endl;
    return 0;
}
```
## Use Cases of Static Keyword
1. Static Variables:
- Useful for counters, configuration settings, or caching results.
2. Static Class Members:
- To create class-level shared data.
- To manage resources like connection pools.
3. Static Functions:
- Utility functions that don’t depend on instance-specific data.

Source: 

https://www.geeksforgeeks.org/static-keyword-cpp/

Code snippet: ChatGPT