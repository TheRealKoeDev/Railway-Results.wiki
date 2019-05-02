## Result ##
Is a plain Monad to detect if a operation was successful.

 ```csharp
    Result successImplicit = true;
    Result errorImplicit = false;
    
    Result success = Result.Success();
    Result error = Result.Error();    
```