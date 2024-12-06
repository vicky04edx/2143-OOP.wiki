# Overriding:

- Overriding in object-oriented programming happens when a subclass gives a specific version of a method that is already in its parent class. The subclass method must have the same name, parameters, and return type as the parent method.

![image](https://github.com/user-attachments/assets/764f4bb6-3b32-45c5-9dfa-eff1760010f0)
Image from: https://www.geeksforgeeks.org/function-overriding-in-cpp/ 

### Important Features:
- Allows a subclass to provide its own behavior while reusing the structure of the parent class.
- Requires inheritance.
- Achieves runtime polymorphism.
- The overridden method in the subclass must be marked with the override keyword (optional in some languages like C++, but recommended for clarity).

## Code example: Base and Derived Class with Overridden Method
```cpp
- #include <iostream>
using namespace std;

class Animal {
public:
    // Virtual method to allow overriding
    virtual void speak() {
        cout << "Animal makes a sound" << endl;
    }
};

class Dog : public Animal {
public:
    // Overriding the speak method
    void speak() override {
        cout << "Dog barks" << endl;
    }
};

class Cat : public Animal {
public:
    // Overriding the speak method
    void speak() override {
        cout << "Cat meows" << endl;
    }
};

int main() {
    Animal* animal;
    Dog dog;
    Cat cat;

    // Base class pointer pointing to derived class object
    animal = &dog;
    animal->speak(); // Calls Dog's overridden method

    animal = &cat;
    animal->speak(); // Calls Cat's overridden method

    return 0;
}
```

## Types of overriding
1. Compile Time Function Overriding:
In compile time function overriding, the function call and the definition is binded at the compilation of the program. Due to this, it is also called early binding or static binding.

2. Runtime Function Overriding using Virtual Function:
In C++, function overriding can occur at both compile time and runtime. Compile-time resolution, or early binding, occurs when the function call is linked to its definition during compilation. Runtime resolution, or late binding, happens during execution and is achieved using virtual functions.

Sources:

https://www.geeksforgeeks.org/function-overriding-in-cpp/

Code snippet: ChatGPT