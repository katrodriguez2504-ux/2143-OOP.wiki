# Composition vs Aggregation

Composition and Aggregation are two types of "HAS-A" relationships in Object-Oriented Programming.  
They describe how objects relate to each other and how they are connected.

---

# Aggregation (Weak HAS-A Relationship)

Aggregation represents a whole part relationship where:

- The part can exist independently of the whole  
- The whole does NOT own the part  
- Lifetime is not tied together  

Example: A Library HAS Books — but books exist even if the library is destroyed.

### Aggregation Example:

```cpp
 class Book 
{
  public:
    string title;
    Book(string t) : title(t) {}
};

 class Library 
{
  public:
    Book* book;   // aggregation (weak ownership)

    Library(Book* b) 
    {
        book = b;   // library uses the book, but does NOT own it
    }

    void showBook() 
    {
        cout << "Library has book: " << book->title << endl;
    }
};
