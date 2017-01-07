Just like Java's `super`, C# has the `base` keyword to reference the parent class.
```cs
public MyClass(int a, string b) : base(a)
{
  this.b = b;
}
```

You of course can use `base` to access members of the base class as well.