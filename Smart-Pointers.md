# Smart Pointers

Smart pointers are C++ objects that behave like regular pointers but automatically manage memory.  
They eliminate the need for manual `delete`, prevent memory leaks, and make dynamic memory safer.

Smart pointers are part of <memory> and follow the RAII principle.

C++ provides three main smart pointers:

1. `unique_ptr`
2. `shared_ptr`
3. `weak_ptr`

---

# Why Smart Pointers?

Manual memory management using `new` and `delete` is error-prone:

- Memory leaks  
- Dangling pointers  
- Double deletes    

Smart pointers handle all of this automatically using destructors.

---

# 1. unique_ptr 

`unique_ptr` represents one owner of a dynamically allocated object.

- Cannot be copied  
- Can be moved  
- Fastest and safest smart pointer  
- Automatically deletes memory when it goes out of scope

---

# 2. shared_ptr 

'shared_ptr' allows multiple pointers to own the same object.
When the last shared_ptr goes out of scope, the memory is freed.

- Reference counting (automatic)
- Safe for shared ownership
- Works well with containers & APIs

---

# 3. weak_ptr 

'weak_ptr' does not own the object.
It refers to a shared_ptr without increasing the reference count.

Used to prevent circular references, such as in trees or graphs.