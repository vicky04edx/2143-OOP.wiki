# Friend Keyword:

- In C++, the friend keyword allows a class or a function to access the private and protected members of another class. This is particularly useful when two or more classes need to work closely together, or when a non-member function requires access to the internals of a class.

## Concepts:

1. Friend Function: 
- A non-member function that has access to the private and protected members of a class.
- Declared using the friend keyword inside the class.

2. Friend Class:
- A class that is allowed to access private and protected members of another class.
- Useful when multiple classes need to share implementation details.

3. Encapsulation and Friend:
- Friendship breaks strict encapsulation but is useful for closely related classes or functions.
- Should be used judiciously to avoid making the class design overly complex or exposing unnecessary details.

### Code examples:

1. Friend Function:
```cpp
#include <iostream>
using namespace std;

class Box {
private:
    double length;

public:
    Box(double len) : length(len) {}

    // Declare a friend function
    friend double getLength(const Box& b);
};

// Definition of the friend function
double getLength(const Box& b) {
    return b.length;  // Accessing private member
}

int main() {
    Box box(10.5);
    cout << "Box length: " << getLength(box) << endl; // Access through friend function
    return 0;
}
```

2. Friend Class:
```cpp
#include <iostream>
using namespace std;

class Engine {
private:
    string engineNumber;

public:
    Engine(const string& engNum) : engineNumber(engNum) {}

    // Declare a friend class
    friend class Car;
};

class Car {
private:
    string brand;

public:
    Car(const string& br) : brand(br) {}

    void showDetails(const Engine& e) {
        cout << "Car Brand: " << brand << endl;
        cout << "Engine Number: " << e.engineNumber << endl; // Accessing private member
    }
};

int main() {
    Engine engine("EN12345");
    Car car("Toyota");

    car.showDetails(engine);
    return 0;
}
```

##
Friends in C++
Purpose
In C++, the friend keyword allows a class or a function to access the private and protected members of another class. This is particularly useful when two or more classes need to work closely together, or when a non-member function requires access to the internals of a class.

Key Concepts
Friend Function:

A non-member function that has access to the private and protected members of a class.
Declared using the friend keyword inside the class.
Friend Class:

A class that is allowed to access private and protected members of another class.
Useful when multiple classes need to share implementation details.
Encapsulation and Friend:

Friendship breaks strict encapsulation but is useful for closely related classes or functions.
Should be used judiciously to avoid making the class design overly complex or exposing unnecessary details.
Example 1: Friend Function
cpp
Copy code
#include <iostream>
using namespace std;

class Box {
private:
    double length;

public:
    Box(double len) : length(len) {}

    // Declare a friend function
    friend double getLength(const Box& b);
};

// Definition of the friend function
double getLength(const Box& b) {
    return b.length;  // Accessing private member
}

int main() {
    Box box(10.5);
    cout << "Box length: " << getLength(box) << endl; // Access through friend function
    return 0;
}
Output:
mathematica
Copy code
Box length: 10.5
Example 2: Friend Class
cpp
Copy code
#include <iostream>
using namespace std;

class Engine {
private:
    string engineNumber;

public:
    Engine(const string& engNum) : engineNumber(engNum) {}

    // Declare a friend class
    friend class Car;
};

class Car {
private:
    string brand;

public:
    Car(const string& br) : brand(br) {}

    void showDetails(const Engine& e) {
        cout << "Car Brand: " << brand << endl;
        cout << "Engine Number: " << e.engineNumber << endl; // Accessing private member
    }
};

int main() {
    Engine engine("EN12345");
    Car car("Toyota");

    car.showDetails(engine);
    return 0;
}
```
### Friendship Is Not Inherited
Friendship is not inherited by derived classes. If class A declares B as a friend, B does not have access to private members of any class derived from A.

Sources: 

https://www.programiz.com/cpp-programming/friend-function-class

https://www.geeksforgeeks.org/friend-class-function-cpp/

Code snippets: ChatGPT

