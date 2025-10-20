# Basic Data Structures

## FastBuffer
```
struct FastBuffer<T>
{
    T* pElems;     // Pointer to memory buffer
    int size;      // Number of elements in list
    int capacity;  // Maximum number of elements that can be stored in the list before
                   // it has to be reallocated
};
```