## Monads
* ### [Result](/TheRealKoeDev/Railway-Results/wiki/Result)
* ### [ResultWithValue](/TheRealKoeDev/Railway-Results/wiki/ResultWithValue)
* ### [ResultWithError](/TheRealKoeDev/Railway-Results/wiki/ResultWithError)
* ### [ResultWithValueOrError](/TheRealKoeDev/Railway-Results/wiki/ResultWithValueOrError)

### Result with Error ##
Is a Monad that contains a Error if the oparation failed.

 ```csharp
    ResultWithError<string> errorImplicit = "Not OK";
    
    ResultWithError<string> success = ResultWithError<string>.Success();
    ResultWithError<string> error = ResultWithError<string>.Error("Not OK");  
```

## Usage ##

* All Results have the Methods Do, OnSuccess, OnError, Either, Match, Bind, BindError, Keep, Ensure.
* If a Result has a Value and OnSuccess, Either, Match, Keep or Ensure is called the path that handles the Success requires the usage of the value. The same goes for the Error.
* All Methods throw an ArgumentNullException if a parameter of Action or Func is null.
* Exceptions are not handled by the Results.