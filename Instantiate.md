# Instantiate:
- To instantiate a class means to create an object of that class. An object is an instance of a class, and instantiation involves allocating memory and initializing the object using the class's constructor.

## Steps to follow:
1. Define the Class: The class acts as a blueprint.
2. Create an Object: Use the class name to declare a variable, which becomes an object of the class.
3. Call the Constructor: The class constructor is invoked (automatically or explicitly) to initialize the object.

## Key Points
- Instantiation is the process of creating objects from a class.
- Constructor Invocation: When you instantiate a class, its constructor initializes the object's state.
- Dynamic Instantiation: Use the new keyword for dynamic object creation, but remember to free memory with delete.

# Code example:
```cpp
#include <iostream>
using namespace std;

// Class definition
class Car {
private:
    string brand;
    int speed;

public:
    // Constructor
    Car(string b, int s) {
        brand = b;
        speed = s;
    }

    // Method to display car details
    void displayDetails() {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};

int main() {
    // Instantiate objects of the class
    Car car1("Toyota", 120);  // Object 1
    Car car2("Honda", 150);   // Object 2

    // Call methods on the objects
    car1.displayDetails();
    car2.displayDetails();

    return 0;
}
```

Sources:

https://www.geeksforgeeks.org/different-ways-to-instantiate-an-object-in-c-with-examples/

Code snippet: ChatGPT