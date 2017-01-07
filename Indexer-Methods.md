Basic implementation.
```cs
public ReturnType this[int i]
{
  get { return (ReturnType)internalList[i]; }
  set { internalList[i] = value; }
}
```

Can use indexing by non-integer types too.
```cs
public ReturnType this[string s] {
  /* ... */
}
```

Multidimensional indexing.
```cs
public ReturnType this[string a, string b] {
  /* ... */
}
```

These can be overloaded so you can use multiple methods of indexing with your custom type.

You can also specify them in an interface.
```cs
public interface IMyContainer
{
  string this[int index] { get; set; }
}
```