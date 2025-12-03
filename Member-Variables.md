# Member Variables

## Definition
Member variables, or data members, are variables that are declared inside a class and belong to the class structure.  
They represent the attributes, characteristics, or properties of an object.

All instance variables and static variables are types of member variables.

---

## Key Points
- Declared inside a class  
- Can be public, private, or protected  
- Used to store the state of an object  
- Accessed through objects 

---

## Example (C++)

```cpp
#include <iostream>
using namespace std;

 class Car 
{
  public:
    string brand;      // member variable
    string model;      // member variable

  private:
    int year;          // private member variable 

  public:
     void setYear(int y) 
    {
        year = y;
    }

     void display() 
    {
        cout << brand << " " << model 
             << " (" << year << ")" << endl;
    }
};

 int main() 
{
    Car c1;

    c1.brand = "Volkswagen";
    c1.model = "Taos";
    c1.setYear(2023);
}
