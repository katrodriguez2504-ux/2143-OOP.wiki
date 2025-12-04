# Delegation

Delegation is a design technique where an object hands off, or delegates, a task to another object that is better suited to perform it.

Instead of doing work itself, a class uses another class to perform part of the behavior.  
This helps keep classes small, manageable, and focused.

---

# Definition

Delegation means one object relies on another object to perform a specific task.  
It is often described as:  
- “Do this for me.”

Delegation promotes reusability and avoids deep inheritance hierarchies.

---

# Example

```cpp
 class Engine 
{
  public:
    void start() 
    {
        cout << "Engine starting..." << endl;
    }
};

 class Car 
{
  private:
    Engine engine;     // car delegates to engine

  public:
    void start() 
    {
        engine.start();  // delegation happens here
    }
};
