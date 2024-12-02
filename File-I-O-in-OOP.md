# File I/O 

- File I/O, which stands for Input/Output, is important in Object-Oriented Programming (OOP) for managing file operations like reading from and writing to files. This process is organized within classes and methods. In C++, we use the <fstream> library to handle file I/O. This library includes three main classes: ifstream for reading files, ofstream for writing files, and fstream for both tasks.

## Concepts:
1. ifstream: Reads files
2. ofstream: Write to files
3. fstream: For both reading and writing. 

## Common File Operations:

- Open and close files.
- Read data from a file.
- Write data to a file.
- Handle errors while working with files.

## Code Example:
```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class FileHandler {
private:
    string filename;

public:
    FileHandler(const string& file) : filename(file) {}

    void writeToFile(const string& content) {
        ofstream outFile(filename, ios::app); // Open file in append mode
        if (!outFile) {
            cerr << "Error opening file for writing!" << endl;
            return;
        }
        outFile << content << endl;
        cout << "Data written to file: " << filename << endl;
        outFile.close();
    }

    void readFromFile() const {
        ifstream inFile(filename);
        if (!inFile) {
            cerr << "Error opening file for reading!" << endl;
            return;
        }

        string line;
        cout << "Contents of the file:" << endl;
        while (getline(inFile, line)) {
            cout << line << endl;
        }
        inFile.close();
    }
};

int main() {
    FileHandler file("example.txt");

    // Writing to file
    file.writeToFile("Hello, World!");
    file.writeToFile("File I/O in C++ is easy.");

    // Reading from file
    file.readFromFile();

    return 0;
}
```

Sources:

https://www.learncpp.com/cpp-tutorial/basic-file-io/

Code snippet: ChatGPT
