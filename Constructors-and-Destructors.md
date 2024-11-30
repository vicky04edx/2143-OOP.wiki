# Constructors and destructors:

- Constructors and destructors are special member functions in C++ that are used to initialize and clean up objects, respectively.
- Constructor: Automatically invoked when an object is created. It is used to initialize the object.
- Destructor: Automatically invoked when an object goes out of scope or is explicitly deleted. It is used to clean up resources.

## Constructors:

### Characteristics: 
1. A constructor has the same name as the class.
2. It does not have a return type (not even void).
3. Constructors can be overloaded to allow multiple ways of initializing an object.

### Types of constructors:
1. Default Constructor:
- Takes no arguments.
- Provided by the compiler if no constructor is defined explicitly
```cpp
class DefaultExample {
public:
    DefaultExample() {
        cout << "Default constructor called!" << endl;
    }
};
```

2. Parameterized Constructor:
- Accepts arguments to initialize object attributes.
```cpp
class ParamExample {
private:
    int x;
public:
    ParamExample(int value) : x(value) {
        cout << "Parameterized constructor called with value: " << x << endl;
    }
};
```
3. Copy Constructor:
- Creates a new object as a copy of an existing object.
```cpp
class CopyExample {
public:
    int x;
    CopyExample(int value) : x(value) {}
    CopyExample(const CopyExample &obj) { // Copy constructor
        x = obj.x;
        cout << "Copy constructor called!" << endl;
    }
};
```
