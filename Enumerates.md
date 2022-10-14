# Numerics

## Typescript

```typescript
export enum Animals {
    Dog = 1,
    Cat = 2
}
```

## C#

In C# those are wrapped into a static class

```csharp
namespace Codeverter
{
    public static class Helper
    {
        public enum Animals
        {
            Dog = 1,
            Cat = 2
        }
    }
}
```

## GO
```golang
package codeverter

const (
	Dog int = 1
	Cat = 2
)
```
## Visual Basic

In Visual Basic those are wrapped into a Module

```vb
Namespace Codeverter
    Module Helper
        Enum Animals
            Dog = 1
            Cat = 2
        End Enum
    End Module
End Namespace
```

# Autoincrementals

## Typescript

```typescript
export enum Animals {
    Dog,
    Cat
}
```

## C#

In C# those are wrapped into a static class

```csharp
namespace Codeverter
{
    public static class Helper
    {
        public enum Animals
        {
            Dog,
            Cat
        }
    }
}
```

## GO
```golang
package codeverter

const (
	Dog int = iota
	Cat
)
```
## Visual Basic

In Visual Basic those are wrapped into a Module

```vb
Namespace Codeverter
    Module Helper
        Enum Animals
            Dog
            Cat
        End Enum
    End Module
End Namespace
```

# Strings

## Typescript

```typescript
export enum Animals {
    Dog = "dog",
    Cat = "cat"
}
```

## C#

In C# those are wrapped into a static class

```csharp
namespace Codeverter
{
    public static class Helper
    {
        public enum Animals
        {
            Dog = "dog",
            Cat = "cat"
        }
    }
}
```

## GO
```golang
package codeverter

const (
	Dog string = "dog"
	Cat = "cat"
)
```