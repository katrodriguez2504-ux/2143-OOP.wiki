# SOLID Principles

The SOLID principles are five guidelines for writing clean and maintainable object oriented software.  
They help reduce bugs, avoid tight coupling, and make systems easier to extend.

SOLID stands for:

- S – Single Responsibility Principle (SRP)  
- O – Open–Closed Principle (OCP)  
- L – Liskov Substitution Principle (LSP)  
- I – Interface Segregation Principle (ISP)  
- D – Dependency Inversion Principle (DIP)  

---

#  S — Single Responsibility Principle (SRP)

A class should have only one reason to change; 
this means one class = one job.

---

# O — Open–Closed Principle (OCP)

Software should be open for extension but closed for modification.
You should be able to add new behavior without changing existing code.

--

# L — Liskov Substitution Principle (LSP)

Subclasses must be substitutable for their base classes without breaking the program.
If class B extends class A, you should be able to use B anywhere A is expected.

---

# I — Interface Segregation Principle (ISP)

Clients should not be forced to depend on interfaces they do not use.
Large interfaces should be split into smaller, more specific ones.

---

# D — Dependency Inversion Principle (DIP)

Depend on abstractions, not concrete implementations.
High-level modules should NOT depend on low-level modules—both should depend on interfaces.