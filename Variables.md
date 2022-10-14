# Typescript
```typescript
var variable: string = "this is a variable";
```
or
```typescript
let variable: string = "this is a variable";
```

# C#
In C# those are wrapped into a static class

```csharp
namespace Codeverter
{
    public static class Helper
    {
        public static string Variable = "this is a variable";
    }
}

```

## Supported types
### string

```csharp
public static string Variable = "this is a variable";
```

### number
```csharp
public static int Variable = 1;
```

### bool
```csharp
public static bool Variable = true;
```

### array
```csharp
public static int[] Numbers = new int[] { 1, 2, 3 };
public static string[] Animals = new string[] { "cat", "dog", "horse" };
```

### datetime
```csharp
public static DateTime Variable = new DateTime(); // original constant assignation as comment
```

### reference
```csharp
public static Variable Variable = null; // original constant assignation as comment
```

# GO
```golang
package codeverter

var Variable string = "this is a variable"
```

## Supported types
### string

```golang
var Variable string = "this is a variable"
```

### number
```golang
var Variable int = 1
```

### bool
```golang
var Variable bool = true
```

### array
```golang
var Numbers []int = []int{1, 2, 3}
var Animals []string = []string{"cat", "dog", "horse"}
```

### datetime
```golang
var Variable time.Time = time.Now() // original constant assignation as comment
```

### reference
```golang
var Variable Foo // original constant assignation as comment
```
# Visual Basic
In C# those are wrapped into a static class

```vb
namespace Codeverter
Namespace Codeverter
    Module Helper
        Dim variable As String = "THIS IS A CONSTANT"
    End Module
End Namespace

```

## Supported types
### string

```vb
Dim variable As String = "THIS IS A CONSTANT"
```

### number
```vb
Dim variable As Integer = 1
```

### bool
```vb
Dim variable As Boolean = true
```

### array
```vb
Dim constant As Integer() = { 1, 2, 3 }
Dim  Animals As String() = { "cat", "dog", "horse" }
```

### datetime
```vb
Dim constant As Date = new DateTime() 'new Date()
```

### reference
```vb
Dim constant As Foo = New Foo() 'new Foo()
```

## Type inference

Supported. For example:

### Typescript
```typescript
let variable = "this is a variable";
```

### C#
```csharp
public static string Variable = "this is a variable";
```

### GO
```golang
var Variable string = "this is a variable"
```

### Visual Basic
```vb
Dim variable As String = "this is a variable"
```