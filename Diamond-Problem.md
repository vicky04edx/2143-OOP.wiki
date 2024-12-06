# Diamond Problem
- The Diamond Problem arises in C++ when a class inherits from two classes that both inherit from a common base class. This creates ambiguity about which base class properties or methods should be inherited.

```cpp
#include <iostream>
using namespace std;

class A {
public:
    void display() {
        cout << "Class A" << endl;
    }
};

class B : public A {};
class C : public A {};

class D : public B, public C {}; // Diamond inheritance

int main() {
    D obj;
    // obj.display(); // Error: Ambiguity
    return 0;
}
```

## Solution: Virtual Inheritance
- To resolve the ambiguity, use virtual inheritance for the intermediate classes.
```cpp
#include <iostream>
using namespace std;

class A {
public:
    void display() {
        cout << "Class A" << endl;
    }
};

class B : virtual public A {}; // Virtual inheritance
class C : virtual public A {}; // Virtual inheritance

class D : public B, public C {};

int main() {
    D obj;
    obj.display(); // Resolved: Single instance of A
    return 0;
}
```

## Summary
- The virtual keyword is crucial for enabling dynamic polymorphism and safe inheritance in C++.
- Virtual inheritance is the solution to the Diamond Problem, ensuring clarity and avoiding redundancy in object hierarchies.

Sources: 

https://www.geeksforgeeks.org/diamond-problem-in-cpp/

Code snippets: ChatGPT