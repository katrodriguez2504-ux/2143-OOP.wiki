# Type Hinting & Type Safety

Type Hinting and Type Safety are principles that help ensure variables, functions, and objects use correct and consistent data types.  
They prevent bugs, improve readability, and make code more reliable.

Although stronger in some languages than others, C++ heavily relies on type safety to avoid errors.

---

# Type Safety

Type Safety means that the language prevents operations on incompatible data types.  
A type safe program ensures that:

- You cannot treat an `int` like a `string`
- You cannot call methods that do not exist
- You cannot mix incompatible types without conversion

---

# Type Safety Example 

```cpp
int age = 25;
string name = "Griffin";

// age = name;        // error — cannot assign string to int
// age = "hello";     // error — incompatible types

cout << age << endl;

---

# Type Hinting

Type Hinting refers to explicitly specifying expected types.
This happens automatically because the language requires type declarations.

---

# Type Hinting Example
```cpp
 int add(int a, int b) 
{
    return a + b;
}
// the compiler knows it needs to return an int and that a and b are ints
