# Classes and Objects

## Definition
A Class is the blueprint for creating objects. It encapsulates data a functions to work in a single unit.

An Object is the actual entity that is made from an instance of a class.


Example: 

#include <iostream>
using namespace std;

class Student 
{
 public:
    string name;
    int id;

    void display() 
    {
        cout << "Name: " << name << ", ID: " << id << endl;
    }
};

int main() 
{
    // create an object of Student
    Student s1;          //object
    s1.name = "Katherine";
    s1.id = 2504;
}