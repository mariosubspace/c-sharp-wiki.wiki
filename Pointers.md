Though rarely used in C# development, you can actually use pointers.  

To use you need to:
* Define the `/unsafe` flag on compilation: `csc /unsafe *.cs`  
* Enable the 'Allow unsafe code' option in Visual Studio.  
* Use the unsafe keyword for blocks and methods.  

### 'unsafe'

```cs
class Program
{
  static void Main(string[] args)
  {
    unsafe
    {
      int myInt = 5;
      Square(&myInt);
    }
  }

  unsafe static void Square(int *n)
  {
    return *n *= *n;
  }
}
```

```cs
unsafe struct Node { /* ... */ }
```

```cs
struct Node
{
  public int Value;
  public unsafe Node* next; // Unsafe field.
}
```

Unlike in C and C++, the * operator must be next to the type for pointer declaration, e.g.,  
```cs
public unsafe Node* left, right; // C#
```
instead of,
```cs
public Node *left, *right; // C, C++
```

### 'stackalloc'
```cs
char* p = stackalloc char[256]; // Declare memory on the stack.
```

### 'fixed'

To prevent a `ReferenceType` from being swept or moved by the GC while
you are using its address, use the `fixed` keyword.
```cs
fixed (MyRefType* p = &refVar)
{
  Console.Write(p->ToString());
}
```

### 'sizeof'
```cs
Console.Write(sizeof(int));

// Must be in an 'unsafe' block for custom types.
unsafe { Console.Write(sizeof(Point)); }
```