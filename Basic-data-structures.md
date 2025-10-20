# FastBuffer

```c++
struct FastBuffer<T>
{
    T* pElems;
    int32_t size;
    int32_t capacity;
};
```

```c++
struct CMwNod // sizeof=0x18
 {
     CMwNod::VTable *vtable;
     CSystemFidFile *pFid;
     int countRef;
     int offset;
 };