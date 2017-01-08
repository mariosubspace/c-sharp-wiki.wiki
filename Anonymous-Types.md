* Anonymous types override `ToString()`, `GetHashCode()`, and `Equals()` to  
perform value-based equality checking.
* The `==` operator compares by reference though.  
* Properties of an anonymous type are read-only.

Example:
```cs
var anon = new { Title = "Hello", Author = "Unknown" };
```
