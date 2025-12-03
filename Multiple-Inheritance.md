# Multiple Inheritance

Multiple inheritance is an OOP feature that allows a class to inherit from more than one base class.  

---

# Definition

Multiple Inheritance occurs when a derived class has two or more parent classes.

---

# Example:
```cpp
#include <iostream>
using namespace std;

 class Engine 
{
  public:
     void start() 
    {
        cout << "Engine started" << endl;
    }
};

 class Radio 
{
  public:
     void playMusic() 
    {
        cout << "Playing music" << endl;
    }
};

// derived class inherits from two bases
 class Car : public Engine, public Radio 
{
};

 int main() 
{
    Car myCar;

    myCar.start();       // from engine
    myCar.playMusic();   // from radio
}



