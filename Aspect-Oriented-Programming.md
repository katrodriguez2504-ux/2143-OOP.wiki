# Aspect Oriented Programming (AOP)

Aspect Oriented Programming is a programming paradigm designed to separate cross cutting concerns from the main business logic of a program.

A cross cutting concern is a piece of functionality that affects multiple parts of a program but does not belong to one specific class.

Examples of cross-cutting concerns:
  
- Security & authentication  
- Error handling  
- Performance monitoring  
- Transactions    

AOP keeps these concerns separate from core logic, improving modularity and maintainability.

---

# Definition

AOP allows developers to isolate behaviors that cut across multiple classes or systems into separate units called *aspects*, so core code remains clean and focused.


---

# Key Concepts in AOP

1. Aspect  
   A module encapsulating a cross-cutting concern.

2. Join Point  
   A point in the program where additional behavior can be inserted (e.g., function call, method execution).

3. Pointcut  
   A rule that selects join points.

4. Advice  
   The code to execute at the join point  
   - Before advice = runs before method  
   - After advice = runs after method  
   - Around advice = wraps code before & after

5. Weaving  
   The process of injecting aspects into the target code (at compile-time, load-time, or runtime).

---

# Why AOP Is Used

- Eliminates duplicated logic  
- Keeps core business code clean  
- Makes cross-cutting features easier to update  
- Improves maintainability  
- Centralizes logging/security concerns  
- Enables powerful instrumentation  

