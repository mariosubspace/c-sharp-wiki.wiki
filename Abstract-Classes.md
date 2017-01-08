How to define an abstract class with an abstract method:
```cs
abstract class MyAbstractClass
{
  public abstract void AbstractMethod();
}
```

How to do the concrete implementation (extend the abstract class and override abstract methods):
```cs
class ConcreteImplementation : MyAbstractClass
{
  public override void AbstractMethod() { /* ... */ }
}
```