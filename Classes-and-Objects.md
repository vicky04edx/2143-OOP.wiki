# Classes and Objects
## Class: 

A blueprint or template for creating objects. It defines a structure that encapsulates attributes (data) and methods (functions) that operate on the data.

## Object: 
An instance of a class. Objects are created from classes and represent specific entities with their own unique state.


In simpler terms, a class is the blueprint, and an object is the constructed item based on the blueprint.

## Characteristics:
1. Classes:
- Define attributes (data members) and methods (functions).
- Can include access modifiers (e.g., public, private, protected) to enforce encapsulation.
- Serve as the basis for creating multiple objects with shared behaviors.
2. Objects:
- Have their own set of attribute values (state).
- Interact with other objects and perform operations through their methods.

### Code Example: 
```cpp
#include <iostream>
using namespace std;

// Class definition
class Car {
private:
    string brand; // Attribute
    int speed;    // Attribute

public:
    // Constructor
    Car(string b, int s) : brand(b), speed(s) {}

    // Method to display car details
    void display() {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }

    // Method to accelerate the car
    void accelerate(int increment) {
        speed += increment;
        cout << brand << " accelerated to " << speed << " km/h!" << endl;
    }
};

// Main function
int main() {
    // Creating objects
    Car car1("Toyota", 100);
    Car car2("Tesla", 120);

    // Interacting with objects
    car1.display();    // Outputs: Brand: Toyota, Speed: 100 km/h
    car2.accelerate(30); // Outputs: Tesla accelerated to 150 km/h!

    return 0;
}
```
### Classes vs. Objects:

|  #  | CLASS | OBJECT |
| :-: | ----------- | ---------------------- |
|  1  | Blueprint for creating objects. | Instance of a class. |
|  2  | No memory allocated until an object is created. | Allocates memory for its attributes.   |
|  3  | Shared structure and behavior for all objects.| Unique state for each instance. |

### How to use them?

- Define classes to encapsulate related data and behavior.
- Use meaningful names for both classes and objects.
- Keep methods and attributes cohesive, ensuring they are relevant to the class's purpose.
- Avoid hardcoding object data—use constructors to initialize attributes.

Source: https://www.geeksforgeeks.org/difference-between-class-and-object/ 

Code snippets: ChatGPT