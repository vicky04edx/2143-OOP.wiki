# Design Patterns
- Design patterns are general, reusable solutions to common problems in software design. They represent best practices and are categorized into three types:

1. Creational Patterns: Deal with object creation (e.g., Singleton, Factory).
2. Behavioral Patterns: Deal with communication between objects (e.g., Observer, Strategy).
3. Structural Patterns: Deal with object composition (e.g., Adapter, Decorator).

## Singleton Pattern

- Ensures a class has only one instance and provides a global point of access to it.

### Steps to implement singleton class in C++:

1. Make all the constructors of the class private.
2. Delete the copy constructor of the class.
3. Make a private static pointer that can point to the same class object (singleton class).
4. Make a public static method that returns the pointer to the same class object (singleton class).

### Code Example: 
```cpp
#include <iostream>
using namespace std;

class Singleton {
private:
    static Singleton* instance;

    // Private constructor to prevent instantiation
    Singleton() {
        cout << "Singleton instance created." << endl;
    }

public:
    // Delete copy constructor and assignment operator
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;

    // Public static method to get the single instance
    static Singleton* getInstance() {
        if (instance == nullptr) {
            instance = new Singleton();
        }
        return instance;
    }

    void display() {
        cout << "Singleton instance at: " << this << endl;
    }
};

// Initialize static member
Singleton* Singleton::instance = nullptr;

int main() {
    Singleton* obj1 = Singleton::getInstance();
    Singleton* obj2 = Singleton::getInstance();

    obj1->display();
    obj2->display(); // Same instance as obj1

    return 0;
}
```

## Factory pattern:
- Encapsulates object creation and allows creating objects without exposing the creation logic.

![image](https://github.com/user-attachments/assets/3a1713c7-18a7-4bbf-b269-f579c7528b7d)

Image from: https://www.geeksforgeeks.org/factory-method-pattern-c-design-patterns/

### Steps to implement singleton class in C++:
1. Define the Abstract Product 
2. Define Concrete Products 
3. Define the Abstract Creator
4. Define Concrete Creators 
5. Client code

### Code Example:

```cpp
#include <iostream>
#include <memory>
using namespace std;

// Abstract product
class Animal {
public:
    virtual void speak() const = 0; // Pure virtual function
    virtual ~Animal() = default;
};

// Concrete products
class Dog : public Animal {
public:
    void speak() const override {
        cout << "Woof! Woof!" << endl;
    }
};

class Cat : public Animal {
public:
    void speak() const override {
        cout << "Meow! Meow!" << endl;
    }
};

// Factory class
class AnimalFactory {
public:
    static unique_ptr<Animal> createAnimal(const string& type) {
        if (type == "dog")
            return make_unique<Dog>();
        else if (type == "cat")
            return make_unique<Cat>();
        return nullptr;
    }
};

int main() {
    auto dog = AnimalFactory::createAnimal("dog");
    auto cat = AnimalFactory::createAnimal("cat");

    dog->speak(); // Woof! Woof!
    cat->speak(); // Meow! Meow!

    return 0;
}
```
## Observer Pattern:
- Defines a one-to-many dependency where multiple objects (observers) are notified when a subject changes state.
### Concepts: 
1. Subject: This is the object that is being observed. It maintains a list of observers and notifies them of state changes.
2. Observer: Observers are objects that are interested in the state changes of the subject. They register with the subject to receive updates.
3. Concrete Subject: The concrete subject class inherits from the subject interface or class and is responsible for maintaining the state and notifying observers when changes occur.
4. Concrete Observer: Concrete observers implement the observer interface or inherit from an observer class. They register themselves with a concrete subject and react to state changes.
### Code example:
```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

// Abstract Observer
class Observer {
public:
    virtual void update(const string& message) = 0;
    virtual ~Observer() = default;
};

// Concrete Observer
class User : public Observer {
private:
    string name;

public:
    User(const string& name) : name(name) {}

    void update(const string& message) override {
        cout << name << " received update: " << message << endl;
    }
};

// Subject
class Channel {
private:
    vector<Observer*> observers;
    string message;

public:
    void subscribe(Observer* observer) {
        observers.push_back(observer);
    }

    void unsubscribe(Observer* observer) {
        observers.erase(remove(observers.begin(), observers.end(), observer), observers.end());
    }

    void notify() {
        for (auto observer : observers) {
            observer->update(message);
        }
    }

    void postMessage(const string& newMessage) {
        message = newMessage;
        notify();
    }
};

int main() {
    Channel techChannel;

    User alice("Alice");
    User bob("Bob");

    techChannel.subscribe(&alice);
    techChannel.subscribe(&bob);

    techChannel.postMessage("New video uploaded!");

    techChannel.unsubscribe(&bob);
    techChannel.postMessage("Live stream starts now!");

    return 0;
}
```

Sources:

https://www.geeksforgeeks.org/implementation-of-singleton-class-in-cpp/

https://refactoring.guru/design-patterns/factory-method/cpp/example

https://www.geeksforgeeks.org/observer-pattern-c-design-patterns/

Code snippets: ChatGPT
