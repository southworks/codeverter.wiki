# Typescript

```typescript
const CONST_VALUE: string = "THIS IS A CONSTANT";
```

# C#

In C# those are wrapped into a static class

```csharp
namespace Codeverter
{
    public static class Helper
    {
        public const string CONST_VALUE = "THIS IS A CONSTANT";
    }
}
```

## Supported types
### string

```csharp
public const string CONST_VALUE = "THIS IS A CONSTANT";
```

### number
```csharp
public const int CONST_VALUE = 1;
```

### bool
```csharp
public const bool CONST_VALUE = true;
```

### array
```csharp
public static readonly int[] NUMBERS = new int[] { 1, 2, 3 };
public static readonly string[] ANIMALS = new string[] { "cat", "dog", "horse" };
```

### datetime
```csharp
public static readonly DateTime CONST_VALUE = new DateTime(); // original constant assignation as comment
```

### reference
```csharp
public static readonly Foo CONST_VALUE = null; // original constant assignation as comment
```

# GO
```golang
package codeverter

const CONST_VALUE string = "THIS IS A CONSTANT"
```

## Supported types
### string

```golang
const CONST_VALUE string = "THIS IS A CONSTANT"
```

### number
```golang
const CONST_VALUE int = 1
```

### bool
```golang
const CONST_VALUE bool = true
```
### array
```golang
var NUMBERS []int = []int{1, 2, 3}
var ANIMALS []string = []string{"cat", "dog", "horse"}
```

### datetime
```golang
var CONST_VALUE time.Time = time.Now() // original constant assignation as comment
```

### reference
```golang
var CONST_VALUE Foo // original constant assignation as comment
```
# Visual Basic

In Visual Basic those are wrapped into a Module

```vb
Namespace Codeverter
{
    Module Helper
    {
        Const CONST_VALUE As String = "THIS IS A CONSTANT"
    }
}
```

## Supported types
### string

```vb
Const CONST_VALUE As String = "THIS IS A CONSTANT"
```

### number
```vb
Const CONST_VALUE AS Integer = 50
```

### bool
```vb
Const CONST_VALUE AS Boolean = True
```

### array
```vb
ReadOnly NUMBERS As Integer() = { 1, 2, 3 }
ReadOnly ANIMALS As String() = { "cat", "dog", "horse" }
```

### datetime
```vb
ReadOnly  CONST_VALUE AS Date = new DateTime() 'original constant assignation as comment
```

### reference
```vb
ReadOnly CONST_VALUE As Foo  = New Foo() 'original constant assignation as comment
```

## Type inference

Supported. For example:

### Typescript
```typescript
const CONST_VALUE = "THIS IS A CONSTANT";
```

### C#
```csharp
public const string CONST_VALUE = "THIS IS A CONSTANT";
```

### GO
```golang
const CONST_VALUE string = "THIS IS A CONSTANT"
```

### Visual Basic
```vb
Const CONST_VALUE As String = "THIS IS A CONSTANT"
```