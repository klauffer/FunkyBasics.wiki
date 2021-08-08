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