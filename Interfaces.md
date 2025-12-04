# Interfaces

Interfaces are created using abstract classes that contain ONLY pure virtual methods.

An interface defines what a class must do — not how it does it.

---

# What Is an Interface?

An interface is:

- A class with only pure virtual functions  
- No data members
- No method implementations  
- A rule or contract that derived classes MUST follow  

# Example:

```cpp
 class Animal 
{
  public:
    virtual void speak() = 0;  // interface method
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
