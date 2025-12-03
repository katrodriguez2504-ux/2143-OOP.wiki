# Class Variables (Static Variables)

## Definition
A class variable, or a static variable, is a variable that belongs to the class itself, not to individual objects.

This means:

- All objects share one common copy of the variable  
- Changing the variable in one object affects ALL objects  
- It is accessed using the class name or through objects

---

## Key Characteristics
- Declared with the keyword static
- Stored in a separate memory area (not inside each object)
- Must be defined outside the class 
- Shared among all instances of the class

---

## Example (C++)

```cpp
#include <iostream>
using namespace std;

 class Counter 
{
  public:
    static int count;   // class variable (shared by all objects)

     Counter() 
    {
        count++;        // increments the shared count
    }
};

 int Counter::count = 0;

 int main() 
{
    Counter c1;
    Counter c2;
    Counter c3;

    cout << "Number of objects created: " << Counter::count << endl;
}
