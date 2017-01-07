If a type implements `IDisposable` you can use a `using` scope to automatically dispose the resource after leaving the scope.

Example without `using`.
```cs
FileInfo fh = new FileInfo("somefile.txt");
FileStream fs = fh.OpenRead();
// Do stuff.
fs.Close();
```

Example with `using`.
```cs
FileInfo fh = new FileInfo("somefile.txt");
using (FileStream fs = fh.OpenRead())
{
  // Do stuff.
}
```