# Instance Variables

## Definition
Instance variables are variables that belong to each object that is created from a class.  
Each object gets its own separate copy of these variables.

They store the data of an object.

---

## Key Characteristics
- Declared inside a class, but outside any method  
- Stored separately for each object  
- Changing one object’s instance variable does NOT affect another  

---

## Example (C++)

```cpp
#include <iostream>
using namespace std;

 class Player 
{
  public:
    int health;     // instance variable
    int score;      // instance variable

    void display() 
    {
        cout << "Health: " << health 
             << ", Score: " << score << endl;
    }
};

 int main() 
{
    Player p1;      // object 1
    Player p2;      // object 2

    p1.health = 100;
    p1.score = 50;

    p2.health = 80;
    p2.score = 20;
}
