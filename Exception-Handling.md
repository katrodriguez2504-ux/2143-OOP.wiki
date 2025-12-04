# Exception Handling

Exception Handling is a mechanism used to manage runtime errors in a controlled and predictable way.  
Instead of crashing, the program can detect, report, and recover from unexpected situations.

exception handling is supported using:

- `try`
- `throw`
- `catch`

---

# What Is an Exception?

An exception is an event that occurs during program execution that disrupts the normal flow of instructions.

Some runtime problems:

- Division by zero  
- Out of range indexing  
- Invalid input  
- Failed memory allocation  
- File not found    

Exceptions allow the program to respond gracefully rather than terminate suddenly.

---

# Example

```cpp
 try 
{
    // code that might cause an error
    throw "something went wrong!";
}
 catch (const char* msg) 
{
    cout << "error: " << msg << endl;
}
