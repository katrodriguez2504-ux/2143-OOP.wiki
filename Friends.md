# Friend

Friend is a keyword used when you want another class (class B) to have access to public, private, and protected functions that are in the first class (class A).

Friendship breaks encapsulation and are used when two classes are being used closely together, so they share data and methods.

---

# Friend Example

```cpp
 class A 
{
    friend class B;  // B is a friend of A
};