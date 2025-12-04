# Final Classes and Final Methods

The final keyword is used to prevent inheritance for classes  
and prevent overriding for methods.  

This helps protect class behavior, enforce design rules, and improve code reliability.

---

# Final Classes

A final class is a class that cannot be inherited.  
No other class may extend it.

A final class is used when:

- Inheritance could break important logic
- The class is stable and should not be modified
- Security or safety requires preventing extension
- You want to enforce composition instead of inheritance

---

# Final Methods

A final method is a member function that cannot be overridden
by any derived class.

They are used when:
- A function should never be modified by subclasses
- Overriding would cause unsafe or unwanted behavior
