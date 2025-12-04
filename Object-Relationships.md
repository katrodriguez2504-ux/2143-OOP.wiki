# Object Relationships

Object relationships describe how classes and objects interact with each other inside an object-oriented system. These relationships help structure code, reduce duplication, and build flexible and maintainable designs.

The three main types of relationships are:

- Association
- Aggregation
- Composition

---

# 1. Association 

Association represents a connection between two classes where:

- Both objects exist independently  
- They know about each other  
- No ownership is implied  

Example: A `Teacher` teaches a `Student`.

# Example

```cpp
 class Student 
{
  public:
    string name;
};

 class Teacher 
{
  public:
    void teach(Student s)
    {
        cout << "Teaching " << s.name << endl;
    }
};
