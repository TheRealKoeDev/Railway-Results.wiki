Is a plain Monad to detect if a operation was successful.

 ```csharp
    Result successImplicit = true;
    Result errorImplicit = false;
    
    Result success = Result.Success();
    Result error = Result.Error();    
```

##### Example #####
```csharp
    public static Result IsEven(int number)
    {
        return number % 2 == 0;
    }

    public static void Main()
    {
    }
```