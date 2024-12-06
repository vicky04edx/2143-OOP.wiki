# Attributes / Properties

- In Object-Oriented Programming, attributes (properties) are the data members associated with a class. They represent the state or characteristics of an object. Attributes are used to store the data that defines an object and are typically combined with methods (functions) to operate on that data.

### Characteristics:
- Defined Within a Class: Attributes are declared as part of a class definition.
- Access Modifiers: The accessibility of attributes can be controlled using modifiers like public, private, or protected.
- Getter and Setter Methods: Many programming languages provide mechanisms to control access and modification of attributes using getter and setter methods (functions). 
- Encapsulation: Attributes are often made private and accessed through methods to ensure data integrity.

### Code Example:
```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string brand;   // Private attribute
    int speed;      // Private attribute

public:
    // Constructor to initialize attributes
    Car(string b, int s) : brand(b), speed(s) {}

    // Getter for brand
    string getBrand() {
        return brand;
    }

    // Setter for brand
    void setBrand(string b) {
        brand = b;
    }

    // Getter for speed
    int getSpeed() {
        return speed;
    }

    // Setter for speed
    void setSpeed(int s) {
        if (s >= 0) {  // Validating input
            speed = s;
        } else {
            cout << "Speed cannot be negative!" << endl;
        }
    }

    // Method to display attributes
    void display() {
        cout << "Car Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};

int main() {
    Car myCar("Tesla", 120); // Create an object with attributes
    myCar.display();         // Outputs: Car Brand: Tesla, Speed: 120 km/h

    myCar.setSpeed(150);     // Update speed using a setter
    cout << "Updated Speed: " << myCar.getSpeed() << " km/h" << endl;

    return 0;
}

```
### Best Practices
- Use meaningful names for attributes that clearly describe their purpose.
- Make attributes private or protected to enforce encapsulation.
- Use getter and setter methods (or properties in languages that support them) for controlled access.

Source: https://stackoverflow.com/questions/16751269/oop-terminology-class-attribute-property-field-data-member 

Code snippets: ChatGPT