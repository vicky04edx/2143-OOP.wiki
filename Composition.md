# Composition:
- Composition is a design principle in OOP where a class is composed of one or more objects from other classes, establishing a "HAS-A" relationship. This means that a class can contain objects of other classes as its members, allowing for complex functionalities to be built by combining simpler, reusable components.

### Characteristics:

- Code Reusability: Classes can be built using existing classes without rewriting functionality.
- Encapsulation: Encapsulates the implementation details of the composed objects, promoting clean interfaces.
- Flexibility: Allows changing or replacing the contained class without altering the containing class's interface.
- Reduced Coupling: Decouples classes, making them easier to test, modify, and maintain.

### Code Example: 
```cpp
#include <iostream>
using namespace std;

// Engine class
class Engine {
public:
    void start() {
        cout << "Engine started!" << endl;
    }
};

// Car class (uses composition to include an Engine)
class Car {
private:
    Engine engine; // Car "has-a" Engine
public:
    void drive() {
        engine.start(); // Car uses its Engine to start
        cout << "Car is driving!" << endl;
    }
};

int main() {
    Car myCar;  // Create a Car object
    myCar.drive();  // Use the Car, which internally uses its Engine
    return 0;
}
```
Source: https://www.geeksforgeeks.org/object-composition-delegation-in-c-with-examples/ 

Code snippets: ChatGPT