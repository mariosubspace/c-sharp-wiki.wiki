```cs
abstract class MyAbstractClass
{
  public abstract void AbstractMethod(); // Not implemented here.
}

class AnotherClass : MyAbstractClass
{
  public override void AbstractMethod() { /* ... */ } // Child class implements method.
}
```