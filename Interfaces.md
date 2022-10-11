# Typescript

```typescript
interface Animal {
    name: string;
    isDomestic(): boolean;
}
```

# C#
```csharp
namespace Codeverter
{
    public interface IAnimal
    {
        string Name { get; set; }
        bool IsDomestic();
    }
}
```

# GO
```golang
package codeverter

type Animal interface {
	IsDomestic() bool
}
```

## Inheritance

### Typescript
```typescript
interface Animal {
    name: string;
    isDomestic(): boolean;
}

interface Feline extends Animal {
    purr(): void;
}
```

### C#
```csharp
namespace Codeverter
{
    public interface IAnimal
    {
        string Name { get; set; }
        bool IsDomestic();
    }

    public interface IFeline : IAnimal
    {
        void Purr();
    }
}
```

### GO
```golang
package codeverter

type Animal interface {
	IsDomestic() bool
}

type Feline interface {
	Animal
	Purr()
}
```