# SOLID Principles: 

- The SOLID principles are five key design rules that help make software easier to understand, change, and maintain. Robert C. Martin introduced these principles, and they are important for writing clear, efficient, and scalable object-oriented code.

![image](https://github.com/user-attachments/assets/522a4268-edca-440a-b30e-9d01227b4b06)
Image from: https://medium.com/@hridoymahmud/mastering-solid-principles-in-next-js-building-scalable-and-maintainable-applications-cdc2e40e869e

## 1. Single Responsibility Principle (SRP)

A class should have only one reason to change, meaning it should only have one job or responsibility. This prevents classes from becoming overly complex and difficult to maintain.

```cpp
#include <iostream>
using namespace std;

class Invoice {
public:
    void generateInvoice() {
        cout << "Invoice generated" << endl;
    }
};

class EmailService {
public:
    void sendEmail() {
        cout << "Email sent" << endl;
    }
};

class InvoiceProcessor {
private:
    Invoice invoice;
    EmailService emailService;

public:
    void processInvoice() {
        invoice.generateInvoice();
        emailService.sendEmail();
    }
};
```
## 2. Open/Closed Principle (OCP)

Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification. This means that the behavior of a class can be extended without changing its existing code.

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual void draw() = 0; // Abstract method
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing Circle" << endl;
    }
};

class Square : public Shape {
public:
    void draw() override {
        cout << "Drawing Square" << endl;
    }
};

class DrawingApp {
public:
    void drawShape(Shape* shape) {
        shape->draw();
    }
};

int main() {
    Circle circle;
    Square square;
    DrawingApp app;

    app.drawShape(&circle); // Drawing Circle
    app.drawShape(&square); // Drawing Square

    return 0;
}
```
## 3. Liskov Substitution Principle (LSP)

Objects of a superclass should be replaceable with objects of its subclasses without affecting the functionality of the program. This ensures that the subclass maintains the behavior expected of the parent class.

```cpp
#include <iostream>
using namespace std;

class Bird {
public:
    virtual void fly() {
        cout << "Flying" << endl;
    }
};

class Sparrow : public Bird {
public:
    void fly() override {
        cout << "Sparrow is flying" << endl;
    }
};

class Ostrich : public Bird {
public:
    // Violation of LSP, Ostrich cannot fly, so fly method should not be called
    void fly() override {
        cout << "Ostrich cannot fly!" << endl;
    }
};
```
## 4. Interface Segregation Principle (ISP)

A client should not be forced to depend on interfaces it does not use. This principle encourages creating smaller, more specific interfaces rather than large, general-purpose ones.

```cpp
#include <iostream>
using namespace std;

class Printer {
public:
    virtual void print() = 0;
};

class Scanner {
public:
    virtual void scan() = 0;
};

class MultiFunctionPrinter : public Printer, public Scanner {
public:
    void print() override {
        cout << "Printing..." << endl;
    }
    void scan() override {
        cout << "Scanning..." << endl;
    }
};
```

## 5. Dependency Inversion Principle (DIP)

High-level modules should not depend on low-level modules. Both should depend on abstractions. Furthermore, abstractions should not depend on details. Details should depend on abstractions.

```cpp
#include <iostream>
using namespace std;

class Database {
public:
    virtual void save() = 0;
};

class MySQLDatabase : public Database {
public:
    void save() override {
        cout << "Saving to MySQL database" << endl;
    }
};

class Application {
private:
    Database* db;

public:
    Application(Database* database) : db(database) {}

    void run() {
        db->save();
    }
};

int main() {
    MySQLDatabase mysqlDb;
    Application app(&mysqlDb);
    app.run(); // Saving to MySQL database
    return 0;
}
```
## Benefits:

- Improved Maintainability: By breaking down the code into smaller, more manageable pieces, you make it easier to update and maintain over time.
- Reusability: SOLID principles promote reusable code, reducing redundancy.
- Flexibility: Adopting these principles makes it easier to extend functionality without breaking existing code.
- Testability: Well-structured, decoupled code is easier to unit test and debug.

Sources:

https://www.geeksforgeeks.org/solid-principle-in-programming-understand-with-real-life-examples/

Code snippet: ChatGPT