# Abstract Classes and Methods

Abstract classes provide a framework or blueprint for other classes to follow.  
They cannot be instantiated and exist to be inherited.

An abstract class is any class that has at least one pure virtual method.

A pure virtual method is a function that has no implementation in the base class and must be overridden in derived classes.

---

# Example

```cpp
 class Animal 
{
  public:
    virtual void speak() = 0;  // pure virtual method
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
