# Structural Design Patterns 

Structural patterns describe how classes and objects are combined to form larger, more complex structures while keeping them flexible and efficient.

The patterns used in OOP:

1. Adapter  
2. Bridge  
3. Composite  
4. Decorator  
5. Facade  
6. Flyweight  
7. Proxy  


---

# Adapter Pattern  

Adaptor Pattern allows incompatible classes to work together by converting one interface into another that the client expects.  
This is useful when integrating old code with new systems or third party libraries.

---

# Bridge Pattern

The bridge pattern separates an abstraction from its implementation so the two can change independently.
This avoids a class explosion when you have many combinations of features and implementations.

---

# Composite Pattern

The composite pattern treats individual objects and groups of objects uniformly, using a tree structure.
It is useful for directories, file systems, etc.

---

# Decorator Pattern

Decorator pattern adds new behavior to objects dynamically without changing their class.
It avoids subclass explosion and supports pluggable behavior.

---

# Facade Pattern

Facade pattern provides a simplified interface to a complex subsystem of classes.
This reduces the complexity for the user.

---

# Flyweight Pattern

The flyweight pattern reduces memory usage by sharing common state between many objects instead of storing duplicate data.
This is useful when dealing with large numbers of small objects.

---

# Proxy Pattern

Proxy pattern provides a substitute or placeholder for another object to control access to it.
These are used for security, remote access, logging, etc.
