# Class Variable
- A class variable is a variable that is shared across all instances of a class. Unlike instance variables, which are unique to each object, class variables are declared using the static keyword and are shared by all objects of the class.

Class variables are typically used when:
- A value needs to be consistent across all instances (e.g., a counter for the number of objects created).
- Shared data or constants are required.

### Characteristics:

- Shared Across Instances: A single memory location is shared for all objects of the class.
- Accessed via Class Name: They can be accessed directly using the class name or through an object.
- Declared with static: The keyword static is used to declare a class variable in many programming languages.
- Initialized Once: They are initialized when the class is loaded.

### Code example:
```cpp
#include <iostream>
using namespace std;

class Example {
private:
    int id; // Instance variable (unique to each object)

public:
    static int count; // Class variable (shared across all instances)

    // Constructor
    Example(int id) : id(id) {
        count++; // Increment the count whenever an object is created
    }

    // Method to display details
    void display() {
        cout << "Object ID: " << id << ", Total Objects: " << count << endl;
    }

    // Static method to get count
    static int getCount() {
        return count;
    }
};

// Define and initialize the static class variable
int Example::count = 0;

int main() {
    Example obj1(1); // Create first object
    obj1.display();  // Outputs: Object ID: 1, Total Objects: 1

    Example obj2(2); // Create second object
    obj2.display();  // Outputs: Object ID: 2, Total Objects: 2

    // Accessing class variable using the class name
    cout << "Total Objects (via static method): " << Example::getCount() << endl;

    return 0;
}
```

|  #  | CLASS VARIABLE | INSTANCE VARIABLE |
| :-: | ----------- | ---------------------- |
|  1  | Shared across all instances. | Unique to each instance. |
|  2  | Allocated once when the class is loaded. | Allocated separately for each object.|
|  3  | Accessed via class name or instance.| Accessed only via instance.  |

### Real-World Analogy

Consider a company:
- Each employee has their own name (instance variable).
- The company has a total number of employees (class variable) that is shared across all employees.

### Best use of class variables:

- Use class variables sparingly to avoid unintentional shared states.
- Initialize class variables explicitly to ensure clarity.
- Use class variables for constants or shared counters.

Source: https://www.geeksforgeeks.org/difference-between-instance-variable-and-class-variable/ 

Code snippets: ChatGPT