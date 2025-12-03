# Constructors and Destructors

Constructors and destructors are class functions used to initialize and clean up objects.

They are automatically called when an object is created and destroyed.

---

# Constructor

## Definition
A constructor is a special method that runs automatically when an object is created.  
It is used to initialize member variables or allocate resources.

### Key Features
- Has the same name as the class
- No return type 
- Called automatically
- Can be overloaded

---

## Example — Constructor 

```cpp
#include <iostream>
using namespace std;

 class Student 
{
  public:
    string name;
    int id;

    // constructor
     Student(string n, int i) 
    {
        name = n;
        id = i;
    }

     void display() 
    {
        cout << name << " - " << id << endl;
    }
    // destructor
     ~Student() 
    {
        cout << "Destructor called for: " << name << endl;
    }
};

 int main() 
{
    Student s1("Katherine", 2504);  
    s1.display();
}
