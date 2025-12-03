# Polymorphism

Polymorphism is one of the core principles of OOP.  
It allows the same function call to behave differently depending on the object that invokes it.

The term comes from Greek meaning "many forms".

---

# Definition

Polymorphism allows objects of different classes to be treated through the same interface but perform actions in their own specific ways.

There are two types of polymorphism:

1. Compile-Time Polymorphism 
   - Achieved through function/method overloading and operator overloading

2. Run-Time Polymorphism 
   - Achieved through virtual functions and method overriding

---

# Why Polymorphism Matters

- Supports flexible, extensible code  
- Enables late binding (deciding behavior at runtime)  
- Allows use of generic interfaces  
- Simplifies maintenance  
- Enables true OOP behavior  

---

# Compile-Time Polymorphism (Overloading)

This happens when multiple functions have:

- the same name
- but different parameters

Example:

```cpp
 class Math 
{
  public:
     int add(int a, int b) 
    {
        return a + b;
    }

     double add(double a, double b) 
    {
        return a + b;
    }
};
