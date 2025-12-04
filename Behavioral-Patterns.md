# Behavioral Design Patterns 

Behavioral patterns focus on how objects interact, how responsibilities are distributed, and how communication occurs between objects.

The behavioral patterns:

1. Observer  
2. Strategy  
3. State  
4. Command  
5. Chain of Responsibility  
6. Mediator  
7. Memento  
8. Iterator  
9. Visitor  
10. Template Method  
11. Interpreter  


---

# Observer Pattern  

The observer pattern allows an object to notify a list of observers automatically whenever its state changes.  
This is used for event systems, GUIs, stock tickers, etc.

---

# Strategy Pattern
Strategy patterns define a family of algorithms, encapsulates each one, and allows them to be swapped at runtime.
These replace if/else or switch heavy logic.

---

# State Pattern
State pattern allows an object to change its behavior when its internal state changes.
This removes long if/else or switch statements.

---

# Command Pattern
The command pattern encapsulates a request as an object, allowing undo/redo, logging, and command queues.
This decouples the object that invokes a command from the object that executes it.

---

# Chain of Responsibility
Chain of responsibility passes a request through a chain of handlers until one handles it.
This avoids coupling between sender and receiver.

---

# Mediator Pattern
The mediator pattern defines an object that centralizes communication between many objects, reducing direct dependencies.
This simplifies complex object relationships.

---

# Memento Pattern
Memento Pattern captures an object’s internal state without exposing its implementation, allowing undo operations.
This is used for undo/redo systems.

---

# Iterator Pattern
Iterator Pattern provides a way to traverse elements of a collection without exposing its underlying implementation.
This makes a standard iteration logic for custom collections.

---

# Visitor Pattern
This separates an algorithm from the object structure on which it operates.
This adds a new operations without modifying classes.

---

# Template Method Pattern
This pattern defines the skeleton of an algorithm in a superclass while letting subclasses override certain steps.
This helps enforce algorithm structure while allowing customization.

---

# Interpreter Pattern
Interpreter Pattern defines a representation of a language grammar and interprets expressions in that language.
It is used in parsers, scripting languages, and expression evaluation.

