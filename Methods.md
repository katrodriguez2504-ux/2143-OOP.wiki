# Methods

## Definition
Methods, or member functions are functions that belong to a class.  
They define the behaviors or actions that objects of the class can perform.

A method can:
- Access member variables  
- Modify object state  
- Perform computations  
- Return values  

---

## Types of Methods
1. **Instance Methods**  
   - Operate on individual objects  
   - Can access instance variables  

2. **Static Methods**  
   - Belong to the class, not objects  
   - Declared using `static`  
   - Cannot access non-static variables  

3. **Getters and Setters**  
   - Used to read/write private variables  
   - Common in encapsulation  

---

## Example (C++)

```cpp
#include <iostream>
using namespace std;

 class Rectangle 
{
  private:
    int width;
    int height;

  public:
    // setter
     void setDimensions(int w, int h) 
    {
        width = w;
        height = h;
    }

    // getter
     int area() 
    {
        return width * height;
    }

    // regular instance
     void display() 
    {
        cout << "Width: " << width 
             << ", Height: " << height 
             << ", Area: " << area() << endl;
    }
};

 int main() 
{
    Rectangle r1;        // create object

    r1.setDimensions(5, 10);  // calling method
    r1.display();             // calling method
}
