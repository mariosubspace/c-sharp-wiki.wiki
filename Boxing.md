Every time you assign a `ValueType` to a `ReferenceType`, e.g.,

```cs
int f = 5;
object oa = f;
```

C# does a 'box' operation: allocates an object on the heap and moves the value from the stack
to the new object.

C# does an 'unbox' operation to do the inverse, and requires casting:

```cs
int g = (int)oa;
```

This is very inefficient speed-wise and memory-wise.