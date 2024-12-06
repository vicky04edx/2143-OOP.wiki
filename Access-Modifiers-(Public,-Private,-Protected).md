# Access Modifiers
- Access modifiers in Object-Oriented Programming define the level of access control for class members (attributes and methods). They determine how and where these members can be accessed in your program.

## Types of access modifiers:
1. Public:
- Members declared as public can be accessed from anywhere in the program.
- Typically used for methods or attributes that need to be accessible externally.

2. Private
- Members declared as private can only be accessed within the same class.
- They are not accessible directly from outside the class.
- Typically used to enforce encapsulation and data hiding.

3. Protected:
- Members declared as protected are accessible within the same class and its derived classes.
- Used when you want to allow child classes access to certain members while keeping them hidden from outside code.

### Code examples:
### PUBLIC:
```cpp
#include <iostream>
using namespace std;

class PublicExample {
public:
    int number;
    void display() {
        cout << "Number: " << number << endl;
    }
};

int main() {
    PublicExample obj;
    obj.number = 10;  // Accessing public member
    obj.display();    // Outputs: Number: 10
    return 0;
}
```
### PRIVATE:
```cpp
#include <iostream>
using namespace std;

class PrivateExample {
private:
    int secretNumber;

public:
    void setNumber(int num) {
        secretNumber = num;
    }
    void display() {
        cout << "Secret Number: " << secretNumber << endl;
    }
};

int main() {
    PrivateExample obj;
    obj.setNumber(42); // Accessing via public method
    obj.display();     // Outputs: Secret Number: 42
    return 0;
}
```
### PROTECTED:
```cpp
#include <iostream>
using namespace std;

class Base {
protected:
    int protectedNumber;

public:
    void setNumber(int num) {
        protectedNumber = num;
    }
};

class Derived : public Base {
public:
    void showNumber() {
        cout << "Protected Number: " << protectedNumber << endl;
    }
};

int main() {
    Derived obj;
    obj.setNumber(99); // Accessing via base class method
    obj.showNumber();  // Outputs: Protected Number: 99
    return 0;
}
```

### Best Practices
- Use `private` by default to ensure encapsulation.
- Use `protected` when designing for inheritance.
- Use `public` sparingly for exposing only the necessary members.

Sources:

https://www.geeksforgeeks.org/access-modifiers-in-c/

Code snippet: ChatGPT