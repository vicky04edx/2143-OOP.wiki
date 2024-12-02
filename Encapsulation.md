# Encapsulation:
- Encapsulation is the practice of bundling data (attributes) and methods (functions) that operate on the data into a single unit, usually a class. It also restricts direct access to some of an object's components, which is achieved using access modifiers (private, protected, public). Encapsulation ensures that the internal details of a class are hidden from the outside world, allowing controlled interaction through public methods.

## Characteristics:
1. Data Hiding:
- Prevents external access to sensitive data.
- Data can only be accessed or modified through controlled interfaces (getters and setters).
2. Improved Maintainability:
- Changes to the internal implementation do not affect external code.
3. Modularity:
- Code is organized into independent classes or modules.

## Code Example:
```cpp
#include <iostream>
using namespace std;

class BankAccount {
private:
    // Private attributes (hidden from external access)
    string accountHolder;
    double balance;

public:
    // Constructor to initialize account details
    BankAccount(string name, double initialBalance) {
        accountHolder = name;
        balance = initialBalance > 0 ? initialBalance : 0; // Prevent negative balance
    }

    // Getter for account holder
    string getAccountHolder() const {
        return accountHolder;
    }

    // Getter for balance
    double getBalance() const {
        return balance;
    }

    // Method to deposit money
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            cout << "Deposited $" << amount << ". New Balance: $" << balance << endl;
        } else {
            cout << "Deposit amount must be positive!" << endl;
        }
    }

    // Method to withdraw money
    void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            cout << "Withdrew $" << amount << ". New Balance: $" << balance << endl;
        } else {
            cout << "Invalid withdrawal amount!" << endl;
        }
    }
};

int main() {
    // Create a bank account object
    BankAccount account("John Doe", 1000);

    // Access and interact with the object using public methods
    cout << "Account Holder: " << account.getAccountHolder() << endl;
    cout << "Initial Balance: $" << account.getBalance() << endl;

    // Perform deposit and withdrawal
    account.deposit(500);
    account.withdraw(200);
    account.withdraw(1500); // Invalid withdrawal

    return 0;
}
```

## Advantages:
- Security: Prevents unauthorized access to sensitive data.
- Flexibility: Allows internal implementation changes without affecting external code.
- Reusability: Encapsulated code is easier to maintain and reuse.

## Real-World Analogy
- Encapsulation is like a vending machine:
- The internal workings (private attributes and methods) are hidden from the user.
- The user interacts with the machine only through its buttons (public methods), without needing to know how it dispenses products.

Sources: 

https://www.geeksforgeeks.org/encapsulation-in-cpp/

https://www.programiz.com/cpp-programming/encapsulation

Code Snippets: ChatGPT