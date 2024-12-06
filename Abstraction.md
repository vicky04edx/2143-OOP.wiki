# Abstraction

- It is the process of hiding implementation details and showing only the essential features of an object. It allows programmers to focus on what an object does rather than how it performs its tasks.

- It is implemented by using [Abstract Classes and Interfaces](https://github.com/vicky04edx/2143-OOP/wiki/Abstract-Classes-and-Interface)

### Benefits of abstraction

- Simplifies code by exposing only relevant details.
- Improves code maintainability and scalability.
- Promotes reusability by defining a common interface for related classes.

### Code Example

```cpp
#include <iostream>
using namespace std;

// Abstract base class
class Payment {
public:
    virtual void processPayment() = 0; // Pure virtual method
    virtual ~Payment() {}
};

class CreditCardPayment : public Payment {
public:
    void processPayment() override {
        cout << "Processing payment via Credit Card." << endl;
    }
};

class PayPalPayment : public Payment {
public:
    void processPayment() override {
        cout << "Processing payment via PayPal." << endl;
    }
};

int main() {
    Payment* payment;

    // Abstraction in action
    payment = new CreditCardPayment();
    payment->processPayment(); // Outputs: Processing payment via Credit Card.

    delete payment;

    payment = new PayPalPayment();
    payment->processPayment(); // Outputs: Processing payment via PayPal.

    delete payment;
    return 0;
}
```

![image](https://github.com/user-attachments/assets/fe63f520-0c6a-4d31-8094-0589ba46eea9)

Image from: https://www.geeksforgeeks.org/abstraction-in-cpp/ 

### How it differs from Encapsulation?
- Abstraction focuses on hiding the implementation, but encapsulation focuses on hiding the data and ensuring controlled access via methods.

Sources:

https://www.geeksforgeeks.org/abstraction-in-cpp/ 

Code snippets: ChatGPT
