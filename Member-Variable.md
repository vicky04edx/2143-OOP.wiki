# Member Variable:
- A member variable is a variable declared inside a class and is part of its definition. These variables are used to hold the state or attributes of an object and can have different access levels (public, private, or protected).

## Characteristics:
1. Scope: Member variables are defined within the class scope but outside all methods or constructors.
2. Lifetime:
- Instance variables: Exist for the lifetime of an object.
- Static variables: Exist for the lifetime of the program.
3. Access Levels:
- Public: Accessible from outside the class.
- Private: Accessible only within the class.
- Protected: Accessible within the class and derived classes.

## Code Example: 
```cpp
#include <iostream>
using namespace std;

class Car {
private:
    // Member variables
    string brand; // Instance variable
    int speed;    // Instance variable
    static int carCount; // Static member variable (shared by all objects)

public:
    // Constructor to initialize member variables
    Car(string b, int s) {
        brand = b;
        speed = s;
        carCount++; // Increment static variable
    }

    // Destructor
    ~Car() {
        carCount--; // Decrement static variable
    }

    // Getter for static variable
    static int getCarCount() {
        return carCount;
    }

    // Method to display details
    void displayDetails() {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};

// Initialize static member variable
int Car::carCount = 0;

int main() {
    Car car1("Toyota", 120);
    Car car2("Honda", 150);

    car1.displayDetails();
    car2.displayDetails();

    cout << "Total cars: " << Car::getCarCount() << endl;

    {
        Car car3("Ford", 180);
        car3.displayDetails();
        cout << "Total cars: " << Car::getCarCount() << endl;
    } // car3 goes out of scope and destructor is called

    cout << "Total cars after car3 is destroyed: " << Car::getCarCount() << endl;

    return 0;
}
```
## Types of Member Variables
1. Instance Member Variables:
- Tied to a specific object.
- Each object has its own copy.
- Example: brand and speed in the code above.
2. Static Member Variables:
- Shared across all objects of the class.
- There is only one copy in memory, regardless of how many objects exist.
- Example: carCount in the code above.

Source:

https://www.geeksforgeeks.org/cpp-variables/