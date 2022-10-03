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
[issue #48](github.com/southworks/codeverter/issues/48)

### datetime
[issue #48](github.com/southworks/codeverter/issues/48)

### reference
[issue #48](github.com/southworks/codeverter/issues/48)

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
var CONST_VALUE []int = []int {1, 2, 3}
```

### datetime
[issue #48](github.com/southworks/codeverter/issues/48)

### reference
[issue #48](github.com/southworks/codeverter/issues/48)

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