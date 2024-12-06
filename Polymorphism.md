# Polymorphism:
- The word "polymorphism" means having many forms. It refers to the ability of a message to appear in different ways. A simple example is a person who can have different roles at the same time. For instance, a man can be a father, a husband, and an employee all at once. This person shows different behaviors in various situations. This concept is called polymorphism. It is an important feature of Object-Oriented Programming.

![image](https://github.com/user-attachments/assets/fa2b7b4e-fcee-44a9-9e64-0c3f1b3683b8)
Image from: https://www.geeksforgeeks.org/cpp-polymorphism/

### 1. Compile-Time Polymorphism:

- Resolved at compile time.
     - Method Overloading: Multiple methods with the same name but different parameters.
     - Operator Overloading: Custom behavior for operators.
### Code example:
```cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    // Overloaded methods
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
};

int main() {
    Calculator calc;

    cout << "Add integers: " << calc.add(3, 4) << endl;       // Calls add(int, int)
    cout << "Add doubles: " << calc.add(3.5, 4.5) << endl;   // Calls add(double, double)

    return 0;
}
```

### 2. Runtime Polymorphism
- Resolved at runtime.
     - Virtual Functions: Base class declares methods as virtual, and derived classes override them.
     - Function Overriding: A derived class provides its implementation of a method declared in the base class.
### Code example:
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() {
        cout << "Animal makes a sound" << endl;
    }
};

class Dog : public Animal {
public:
    void speak() override {
        cout << "Dog barks" << endl;
    }
};

class Cat : public Animal {
public:
    void speak() override {
        cout << "Cat meows" << endl;
    }
};

int main() {
    Animal* animal;
    Dog dog;
    Cat cat;

    animal = &dog;
    animal->speak(); // Calls Dog's speak() method

    animal = &cat;
    animal->speak(); // Calls Cat's speak() method

    return 0;
}
```

## 
Polymorphism
Overview
Polymorphism, one of the core principles of object-oriented programming (OOP), allows objects to be treated as instances of their parent class rather than their actual class. It enables a single interface to represent different types and behaviors, improving code flexibility and reusability.

The term "polymorphism" means "many forms." It can be achieved in two main ways:

Compile-time polymorphism (Static Polymorphism): Achieved through method overloading and operator overloading.
Runtime polymorphism (Dynamic Polymorphism): Achieved through method overriding and virtual functions.
Types of Polymorphism
1. Compile-Time Polymorphism
Resolved at compile time.
Achieved using:
Method Overloading: Multiple methods with the same name but different parameters.
Operator Overloading: Custom behavior for operators.
Example in C++:

cpp
Copy code
#include <iostream>
using namespace std;

class Calculator {
public:
    // Overloaded methods
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
};

int main() {
    Calculator calc;

    cout << "Add integers: " << calc.add(3, 4) << endl;       // Calls add(int, int)
    cout << "Add doubles: " << calc.add(3.5, 4.5) << endl;   // Calls add(double, double)

    return 0;
}
Output:

sql
Copy code
Add integers: 7
Add doubles: 8
2. Runtime Polymorphism
Resolved at runtime.
Achieved using:
Virtual Functions: Base class declares methods as virtual, and derived classes override them.
Function Overriding: A derived class provides its implementation of a method declared in the base class.
Example in C++:

cpp
Copy code
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() {
        cout << "Animal makes a sound" << endl;
    }
};

class Dog : public Animal {
public:
    void speak() override {
        cout << "Dog barks" << endl;
    }
};

class Cat : public Animal {
public:
    void speak() override {
        cout << "Cat meows" << endl;
    }
};

int main() {
    Animal* animal;
    Dog dog;
    Cat cat;

    animal = &dog;
    animal->speak(); // Calls Dog's speak() method

    animal = &cat;
    animal->speak(); // Calls Cat's speak() method

    return 0;
}
## Key Benefits of Polymorphism
- Code Reusability: Write code once and use it with different types.
- Extensibility: Easily add new behaviors or types without changing existing code.
- Flexibility: Use the same interface for different types of objects.
- Simplified Code: Focus on the base interface without worrying about implementation details.

Source: 

https://www.geeksforgeeks.org/cpp-polymorphism/

Code snippets: ChatGPT