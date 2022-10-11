# Typescript

```typescript
interface Animal {
    name: string;
    age: number;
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
        int Age { get; set; }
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