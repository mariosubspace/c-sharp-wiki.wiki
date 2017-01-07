You can mark a method as overrideable with the `virtual` keyword.
```cs
public virtual void OverrideableMethod() { }

// Then, in the child class:
public override void OverrideableMethod() { }
```

You can call the parent method with:
```cs
base.OverrideableMethod();
```

You can prevent a method from further being overridden by sealing it.
```cs
public override sealed void OverrideableMethod() { }
```