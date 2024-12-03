# Instance Variable:
- An instance variable is a variable that is specific to one object in a class. Each object has its own copy of the instance variables. This feature allows each object to keep track of its own state.

## Characteristics:
- Scope: Defined within the class but outside any method, constructor, or destructor.
- Lifetime: The lifetime of an instance variable is tied to the lifetime of the object. Once the object is destroyed, its instance variables are also destroyed.
- Access: Accessed using the object of the class, typically with the dot operator (e.g., object.variableName).
- Storage: Each object gets its own separate memory allocation for the instance variables.

## Code Example:
```cpp
#include <iostream>
using namespace std;

class Car {
private:
    // Instance variables
    string brand;
    int speed;

public:
    // Constructor to initialize instance variables
    Car(string b, int s) {
        brand = b;
        speed = s;
    }

    // Method to display car details
    void displayDetails() {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }

    // Method to modify speed
    void setSpeed(int newSpeed) {
        speed = newSpeed; // Modifies the instance variable `speed` for this object
    }
};

int main() {
    // Create two objects of the class
    Car car1("Toyota", 120);
    Car car2("Honda", 150);

    // Display details of both cars
    car1.displayDetails();
    car2.displayDetails();

    // Modify the speed of car1
    car1.setSpeed(140);

    // Display details again
    cout << "\nAfter modifying car1's speed:\n";
    car1.displayDetails();
    car2.displayDetails();

    return 0;
}
```
### Instance Variables vs Class Variables:
- Instance Variables: Belong to an object; each object has its own copy.
- Class Variables (Static Variables): Shared among all objects of the class; only one copy exists, regardless of the number of objects.

### Best Practices
- Use appropriate access modifiers (private or protected) to encapsulate instance variables.
- Provide getter and setter methods to control access to the variables.
- Ensure instance variables represent meaningful properties of the class to avoid redundant or unused data.

Sources: 

https://www.geeksforgeeks.org/cpp-variables/

Code snippets: ChatGPT
