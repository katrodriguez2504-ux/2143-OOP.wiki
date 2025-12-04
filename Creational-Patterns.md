# Creational Design Patterns

Creational patterns focus on how objects are created.  
They provide flexible ways to instantiate classes while hiding complex construction logic from the client.

These patterns help achieve:

- Encapsulation of object creation  
- Decoupling between classes  
- Flexibility in which objects get created  
- Cleaner, reusable code  

The creational design patterns are:

1. Singleton
2. Factory Method
3. Abstract Factory
4. Prototype
5. Builder

---

# 1. Singleton Pattern

Ensures a class has only one instance, and provides a global access point to it.

Used for:

- Loggers  
- Configuration managers  
- Resource managers  
- Database connections  

---

# 2. Factory Method

A pattern where a base class provides an interface for creating objects,
but subclasses decide which object to create.

This is used to avoid:
- Directly instantiating objects
- Hard-coding types in client code

---

# 3. Abstract Factory Pattern

This provides an interface for creating families of related objects
without specifying their concrete classes.

This is used when:
- You need to create groups of related products

---

# 4. Prototype Pattern

Creates new objects by copying existing ones instead of instantiating new ones from scratch.

This is useful when:
- Object creation is expensive
- You need many similar objects
- You want to clone objects at runtime

---

# 5. Builder Pattern 

The builder pattern separates construction from representation.
This is useful when creating objects with many optional parameters.