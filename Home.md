**FunkyBasics** is a simple set of functional programming objects to help make your C# code easier and simpler to write. until I get more time to write up this wiki in more detail, please see the unit tests. they are great living documentation of how to use the code.

## Setup

Install the package via NuGet first:
`Install-Package FunkyBasics`

## Code Examples

### BooleanResult
```csharp
var booleanResult = new BooleanResult.True();
var myString = booleanResult.Match(() => "I'll return this value", () => "I won't return this value");
```

### MaybeResult
```csharp
var maybeResult = new MaybeResult<string>.Just("I'll return this value");
var myString = maybeResult.Match("I won't return this value", x => x);
```