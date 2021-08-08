**FunkyBasics** is a simple set of functional programming objects to help make your C# code easier and simpler to write. until I get more time to write up this wiki in more detail, please see the unit tests. they are great living documentation of how to use the code.

## Setup

Install the package via NuGet first:
`Install-Package FunkyBasics`

## Code Examples

### BooleanResult

#### Basic Matching on True

```csharp
var booleanResult = new BooleanResult.True();
var myString = booleanResult.Match(() => "I'll return this value", () => "I won't return this value");
```

#### Basic Matching on False

```csharp
var booleanResult = new BooleanResult.False();
var myString = booleanResult.Match(() => "I won't return this value", () => "I'll return this value");
```

### MaybeResult

#### Basic Matching on the Just Case

```csharp
var maybeResult = new MaybeResult<string>.Just("I'll return this value");
var myString = maybeResult.Match("I won't return this value", x => x);
```

#### Basic Matching on the Nothing Case

```csharp
var maybeResult = new MaybeResult<string>.Nothing();
var myString = maybeResult.Match("I'll return this value", x => x);
```

#### Using the Functor method(Select) to Map Result

```csharp
var maybeResult = new MaybeResult<bool>.Just(true);
MaybeResult<string> mappedResult = maybeResult.Select(x => x ? "Correct Answer" : "Incorrect Answer");
var answer = mappedResult.Match("Another Incorrect Answer", x => x);
```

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