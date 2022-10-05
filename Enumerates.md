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