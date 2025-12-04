# Public, Private, Protected

Public, Private, and Protected control which parts of code can access class members.  
They enforce security, structure, and information hiding within OOP.

There are three main access modifiers:

- public
- private
- protected

---

# public

members declared as public are accessible:

- inside the class  
- outside the class  
- from objects  
- from functions  

---

# private

members declared as private are accessible:

- only accessible within the class

----

# protected

members declared as protected are accessible:

- inside the class
- inside derived classes

---


### Public Example
```cpp
 class Person 
{
 public:
    string name;

    void sayName() 
    {
        cout << name << endl;
    }
};

---

# Private Example
```cpp
 class BankAccount 
{
  private:
    double balance;  // cannot be accessed outside

  public:
     void deposit(double amount) 
    {
        balance += amount;  // valid
    }
};

---

# Protected Example
```cpp
 class Animal 
{
  protected:
    int age;  // visible to derived classes
};

 class Dog : public Animal 
{
  public:
    void setAge(int a) 
    {
        age = a;  // allowed
    }
};



