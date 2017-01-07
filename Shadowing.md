Instead of overriding, you can completely replace (shadow) the parent method, property or field.
```cs
public new int MyProperty { get; set; }
public new void MyMethod() { }
```

You can still access the parent's original member by explicit casting.
```cs
((Parent)child).MyMethod();