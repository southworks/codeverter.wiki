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
# Visual Basic
```vb
Namespace Codeverter
    Public Interface IAnimal
        Property Name As String
        Function IsDomestic() As Boolean
    End Interface
End Namespace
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

### Visual Basic
```vb
Namespace Codeverter
    Public Interface IAnimal
        Property Name As String
        Function IsDomestic() As Boolean
    End Interface

    Public Interface IFeline : IAnimal
        Sub Purr()
    End Interface
End Namespace
```