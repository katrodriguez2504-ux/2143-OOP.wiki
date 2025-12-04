# Memory Management

Memory management refers to how a program allocates, uses, and frees memory.  
The programmer has direct control over memory, which offers power and efficiency — but also requires responsibility to avoid issues like memory leaks, dangling pointers, and invalid access.

C++ provides two primary memory areas:

- Stack — automatic storage  
- Heap — dynamic storage  

---

# Stack Memory 

Stack memory is:

- is automatically allocated and deallocated  
- stores local variables  
- is fast  
- requires no manual cleanup  

---

# Heap Memory 

Heap memory:
- must be manually allocated using new
- must be manually freed using delete
- should be used for objects needing dynamic lifetime
- is slower due to manual allocation

---

# New and Delete

New and Delete are keywords that are used when dynamically allocating memory.

Using these help prevent memory leaks.