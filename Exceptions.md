Fatal system exceptions extend `SystemException` and are thrown by the CLR. Extend
`ApplicationException`, or just `Exception`, for app-related exceptions.

You don't have to specify an exception in try-catch.
```cs
try { }
catch { }
```

If you do, the syntax is the same as in Java.
```cs
try { }
catch (Exception e) { }
```

You can rethrow an exception by just calling throw in the catch block.
```cs
try {}
catch
{
  // Stuff.
  throw;
}
```

Throwing exceptions is the same as in Java too.
```cs
throw new SomeException();
```

If an exception happens while handling another, the proper practice is to shove
the inner exception in a new one of the parent type.
```cs
try { }
catch (CustomException ce)
{
  try { }
  catch (Exception ie)
  {
    throw new CustomException(ce.Message, ie);
  }
}
```

### Exception Filters

Use `when` to conditionally run code in a catch block.
```cs
try {}
catch (Exception e) when (isDebuggingOn) {}
```