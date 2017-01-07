Properties are an implementation of the accessor/mutator (getter/setter) pattern.

A basic .NET property:
```cs
public int SomeInt
{
  get { return myInt; }
  set {  myInt = value; }
}
```

### Auto-Properties

```cs
public int SomeInt { get; set; }
```

This uses a private field internally and sets that to a default value.

For ReferenceTypes, the default value is null; which can be a problem. In many cases,
the default value will not be what you want. The solution to this is to assign a default
value in the constructor. Alternatively, C# 6.0 includes a special syntax.

```cs
public string SomeString { get; set; } = "Default value.";
```