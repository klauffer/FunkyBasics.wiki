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