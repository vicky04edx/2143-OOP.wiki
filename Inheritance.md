# Inheritance:

- Inheritance is a fundamental feature of object-oriented programming (OOP) that allows one class (child or derived class) to inherit properties and behaviors (attributes and methods) from another class (parent or base class). It promotes reusability and hierarchical class relationships.

## Concepts:
1. Base Class and Derived Class:
- The base class is the class whose members are inherited.
- The derived class is the class that inherits from the base class.

2. Access Control: Determines how members of the base class are accessible in the derived class.
- Public inheritance: Public and protected members of the base class become public and protected in the derived class.
- Protected inheritance: Public and protected members of the base class become protected in the derived class.
- Private inheritance: Public and protected members of the base class become private in the derived class.

3. Types of Inheritance:

- Single Inheritance: A derived class inherits from one base class.
- Multiple Inheritance: A derived class inherits from more than one base class.
- Multilevel Inheritance: A class derives from another derived class.
- Hierarchical Inheritance: Multiple classes inherit from a single base class.
- Hybrid Inheritance: A combination of two or more types of inheritance.

## Code Examples:
1. Single Inheritance:
```cpp
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    void eat() {
        cout << "This animal eats food." << endl;
    }
};

// Derived class
class Dog : public Animal {
public:
    void bark() {
        cout << "The dog barks." << endl;
    }
};

int main() {
    Dog myDog;
    myDog.eat();  // Inherited from base class
    myDog.bark(); // Specific to derived class
    return 0;
}
```
2. Multilevel Inheritance:
```cpp
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    void eat() {
        cout << "This animal eats food." << endl;
    }
};

// Derived class
class Mammal : public Animal {
public:
    void walk() {
        cout << "This mammal walks on land." << endl;
    }
};

// Further derived class
class Dog : public Mammal {
public:
    void bark() {
        cout << "The dog barks." << endl;
    }
};

int main() {
    Dog myDog;
    myDog.eat();  // Inherited from Animal
    myDog.walk(); // Inherited from Mammal
    myDog.bark(); // Specific to Dog
    return 0;
}
```
3. Multiple Inheritance:
```cpp
#include <iostream>
using namespace std;

// Base class 1
class Person {
public:
    void speak() {
        cout << "Person speaks." << endl;
    }
};

// Base class 2
class Worker {
public:
    void work() {
        cout << "Worker works." << endl;
    }
};

// Derived class
class Engineer : public Person, public Worker {
public:
    void design() {
        cout << "Engineer designs." << endl;
    }
};

int main() {
    Engineer eng;
    eng.speak();  // From Person
    eng.work();   // From Worker
    eng.design(); // Specific to Engineer
    return 0;
}
```

## Virtual Functions and Overriding: 
Inheritance supports polymorphism, allowing derived classes to override base class methods.

## Advantages:
- Promotes code reuse.
- Models real-world hierarchies effectively.
- Enables polymorphism for flexible and scalable designs.

Sources: 

https://www.geeksforgeeks.org/inheritance-in-c/

Code snippets: ChatGPT