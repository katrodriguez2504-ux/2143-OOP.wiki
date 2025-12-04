# Mixin Classes

A mixin is a kind of class used to add small, reusable pieces of functionality to other classes.  
A mixin is not a full standalone class, it is designed to be inherited in addition to another class.

Mixins are used to “mix in” extra behavior without forcing complex inheritance structures.

---

# Definition

A Mixin Class is a class that provides additional methods or behaviors that other classes can inherit to gain extra functionality, without being part of the primary inheritance hierarchy.

Key characteristics of mixins:

- They provide optional features
- They are usually small and focused
- They avoid deep inheritance chains
- They support code reuse
- They do NOT represent an "is-a" relationship  

---

# Example 

```cpp
 class TimerMixin 
{
  public:
    void startTimer() 
   { cout << "Timer started\n"; }
    void stopTimer()  
   { cout << "Timer stopped\n"; }
};

 class Downloader : public TimerMixin 
{
  public:
    void downloadFile() 
    {
        startTimer();
        cout << "Downloading..." << endl;
        stopTimer();
    }
};
