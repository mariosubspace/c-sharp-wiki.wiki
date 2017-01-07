The `partial` keyword allows classes to be split among multiple files. The file names don't matter,
only that the class name and namespace are the same.

This is one way you could split things up:

```cs
// Cookie.cs
partial class Cookie
{
  // Methods
  // Properties
}
```

```cs
// Cookie.Boilerplate.cs
partial class Cookie
{
  // Field data
  // Constructors
}
```