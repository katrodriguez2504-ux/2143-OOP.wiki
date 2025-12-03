# Encapsulation

Encapsulation is one of the four core principles of OOP.  
It refers to bundling variables and methods together while restricting direct access to the internal state of an object.

---

# Definition

Encapsulation means:

- Keeping an object’s internal data private
- Providing controlled access using public methods
- Protecting the internal state from unintended modification
- Hiding the implementation and exposing only what is necessary

Encapsulation implements information hiding, one of the most important OOP design principles.

---

# Why Encapsulation Matters

- Protects data from accidental or harmful modification  
- Maintains control over how data is accessed and changed  
- Makes code easier to maintain and debug  
- Prevents misuse of an object    

---

# Access Modifiers in Encapsulation

| Modifier | Meaning | Accessible By |
|---------|----------|----------------|
| **public** | Visible everywhere | All code |
| **private** | Hidden from outside the class | Only class itself |
| **protected** | Visible to class + subclasses | Class + derived classes |

Encapsulation typically uses private variables + public methods.

---

# Example 

```cpp
#include <iostream>
using namespace std;

 class BankAccount 
{
  private:
    double balance;     // private data 

  public:
    // constructor
     BankAccount(double initial) 
    {
        balance = initial;
    }

    // public method to deposit
     void deposit(double amount) 
    {
        if (amount > 0)
            balance += amount;
    }

    // public method to withdraw
     void withdraw(double amount) 
    {
        if (amount > 0 && amount <= balance)
            balance -= amount;
    }

    // getter method (read-only access)
     double getBalance()
    {
        return balance;
    }
};

 int main() 
{
    BankAccount account(100.0);    // starting balance

    account.deposit(50.0);         // valid
    account.withdraw(30.0);        // valid

    cout << "Balance: " << account.getBalance() << endl;

    // account.balance = 9999;  // not valid because it is private

    return 0;
}
