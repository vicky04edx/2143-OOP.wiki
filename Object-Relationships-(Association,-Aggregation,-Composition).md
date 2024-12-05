# Object Relationships (Association, Aggregation, Composition)
- Object relationships in Object-Oriented Programming (OOP) describe how objects interact with one another in a program. In C++, the three primary types of object relationships are:

## 1. Association:

To qualify as an association, an object and another object must have the following relationship:

- The associated object (member) is otherwise unrelated to the object (class)
- The associated object (member) can belong to more than one object (class) at a time
- The associated object (member) does not have its existence managed by the object (class)
- The associated object (member) may or may not know about the existence of the object (class)

### Real life exammple:
- The relationship between doctors and patients is a great example of an association. The doctor clearly has a relationship with his patients, but conceptually it’s not a part/whole (object composition) relationship. A doctor can see many patients in a day, and a patient can see many doctors (perhaps they want a second opinion, or they are visiting different types of doctors). Neither of the object’s lifespans are tied to the other.

### Code example: 
```cpp
#include <iostream>
using namespace std;

class Student {
public:
    void attendClass() {
        cout << "Student is attending a class." << endl;
    }
};

class Classroom {
public:
    void conductLecture() {
        cout << "Classroom is conducting a lecture." << endl;
    }
};

int main() {
    Student student;
    Classroom classroom;

    // Association: Both objects interact without ownership
    student.attendClass();
    classroom.conductLecture();

    return 0;
}
```
## 2. Aggregation:

To qualify as an aggregation, a whole object and its parts must have the following relationship:

- The part (member) is part of the object (class)
- The part (member) can (if desired) belong to more than one object (class) at a time
- The part (member) does not have its existence managed by the object (class)
- The part (member) does not know about the existence of the object (class)

### Real life example: 
- Think about how a person relates to their home address. Every person has an address, but that address can be shared by more than one person, like you and your roommate or partner. The address usually existed before you moved in and will still be there after you leave. A person knows their address, but the address does not know who lives there. This is an aggregate relationship.

### Code example:
```cpp
#include <iostream>
#include <vector>
using namespace std;

class Book {
public:
    string title;

    Book(string t) : title(t) {}
    void display() {
        cout << "Book: " << title << endl;
    }
};

class Library {
public:
    vector<Book*> books; // Library aggregates books

    void addBook(Book* book) {
        books.push_back(book);
    }

    void showBooks() {
        for (auto book : books) {
            book->display();
        }
    }
};

int main() {
    Book b1("C++ Programming");
    Book b2("Data Structures");

    Library library;
    library.addBook(&b1);
    library.addBook(&b2);

    // Aggregation: Books exist independently of the library
    library.showBooks();

    return 0;
}
```

## 3. Composition:

To qualify as a composition, an object and a part must have the following relationship:

- The part (member) is part of the object (class)
- The part (member) can only belong to one object (class) at a time
- The part (member) has its existence managed by the object (class)
- The part (member) does not know about the existence of the object (class)

### Real life examples:

Object composition shows a `HAS-A` relationship between two objects. For example, a car has a transmission. Your computer has a CPU. You have a heart. The complex object is often called the whole or the parent. The simpler object is usually called the part, child, or component.

### Code example:
```cpp
#include <iostream>
using namespace std;

class Engine {
public:
    Engine() {
        cout << "Engine created." << endl;
    }

    ~Engine() {
        cout << "Engine destroyed." << endl;
    }
};

class Car {
private:
    Engine engine; // Composition: Car owns the engine

public:
    Car() {
        cout << "Car created." << endl;
    }

    ~Car() {
        cout << "Car destroyed." << endl;
    }
};

int main() {
    {
        Car car; // Car and its engine are created together
    } // Car and its engine are destroyed together

    return 0;
}
```

Sources:

https://www.learncpp.com/cpp-tutorial/association/ 

https://www.learncpp.com/cpp-tutorial/aggregation/

https://www.learncpp.com/cpp-tutorial/composition/

Code snippetes: ChatGPT
