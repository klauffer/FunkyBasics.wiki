### EitherResult

#### Basic Matching

```csharp
var expectedString = "The Answer";
var either = new EitherResult<string, int>.Left(expectedString);
var answer = either.Match(x => x, y => y.ToString());
```

#### Using the BiFunctor method(SelectBoth) to Map Results

```csharp
var expectedInt = 1;
var eitherResult = new EitherResult<double, int>.Right(expectedInt);
EitherResult<string, string> mappedEitherResult = eitherResult.SelectBoth(x => x.ToString(),
                                                                          y => y.ToString());
```