# Static Methods and Variables

Static methods and static variables belong to the class itself, not to individual objects.  
They are shared across all objects and are useful for tasks that do not require object specific data.

---

# Static Variables

## Definition
A static variable, or a class variable, is shared by all objects of a class.  
It exists in memory only once, no matter how many objects are created.

### Key Properties
- Declared using the static keyword  
- Shared among all objects  
- Must be defined outside the class  
- Accessed using ClassName::variable  

---

## Example — Static Variable

```cpp
#include <iostream>
using namespace std;

 class Counter 
{
  public:
    static int count;    // static/class variable

     Counter() 
    {
        count++;         
    }
};

// define the static variable outside the class
int Counter::count = 0;

 int main() 
{
    Counter c1;
    Counter c2;
    Counter c3;

    cout << "Objects created: " << Counter::count << endl;
}
