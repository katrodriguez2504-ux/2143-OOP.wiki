# Virtual Functions

Virtual functions allow runtime polymorphism.  
They enable the program to decide which version of a function to call at runtime, based on the object’s actual type — not the pointer type.


---

# What Is a Virtual Function?

A virtual function:

- Is declared with the keyword `virtual`
- Allows derived classes to override it
- Supports runtime polymorphism
- Ensures the correct method runs based on the object type

# Example:

```cpp
 class Animal 
{
  public:
    virtual void speak() 
    {      // virtual function
        cout << "Animal sound" << endl;
    }
};

 class Dog : public Animal 
{
  public:
    void speak() override 
    {
        cout << "Bark!" << endl;
    }
};

 int main() 
{
    Animal* a = new Dog();
    a->speak();   
    delete a;
}

