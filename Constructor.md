# Visibility

## Default/Public

### Typescript

```typescript
class Foo {
    constructor() {
        // initialization here
    }
}
```

### C#

```csharp
namespace Codeverter
{
    public class Foo
    {
        public Foo()
        {
            //         // initialization here
        }
    }
}
```

### GO
```golang
package codeverter

type Foo struct {
}

func NewFoo() *Foo {
	f := Foo{}
	//        // initialization here
	return &f
}
```
### Visual Basic

```vb
Namespace Codeverter
    Public Class Foo
        Public Sub Foo()
            ' // initialization here
        End Sub
    End Class
End Namespace
```

## Protected

### Typescript

```typescript
class Foo {
    protected constructor() {
        // initialization here
    }
}
```

### C#
```csharp
namespace Codeverter
{
    public class Foo
    {
        protected Foo()
        {
            //         // initialization here
        }
    }
}
```

### GO
Protected constructor as converted as PUBLIC

```golang
package codeverter

type Foo struct {
}

func NewFoo() *foo {
	f := foo{}
	//        // initialization here
	return &f
}
```
### Visual Basic
```vb
Namespace Codeverter
    Public Class Foo
        Protected Sub Foo()
            ' // initialization here
        End Sub
    End Class
End Namespace
```

## Private

### Typescript

```typescript
class Foo {
    private constructor() {
        // initialization here
    }
}
```

### C#
```csharp
namespace Codeverter
{
    public class Foo
    {
        private Foo()
        {
            //         // initialization here
        }
    }
}
```

### GO
Private constructor as converted as PUBLIC

```golang
package codeverter

type Foo struct {
}

func NewFoo() *foo {
	f := foo{}
	//        // initialization here
	return &f
}
```
### Visual Basic
```vb
Namespace Codeverter
    Public Class Foo
        Private Sub Foo()
            ' // initialization here
        End Sub
    End Class
End Namespace
```

# [[Body|Functions#body]]

# [[Variable/Constant declaration|Functions#variableconstant-declaration]]

# [[Parameters|Functions#parameters]]

# Property declaration

If visibility level was added to the constructor parameters, those are converted as properties.

## Typescript
```typescript
class Foo {
    constructor(public bar: string) {
        // initialization here
    }
}
```

## C#
```csharp
namespace Codeverter
{
    public class Foo
    {
        public string Bar { get; set; }

        public Foo()
        {
            //         // initialization here
        }
    }
}
```

## GO
```golang
package codeverter

type Foo struct {
	Bar string
}

func NewFoo() *Foo {
	f := Foo{}
	//        // initialization here
	return &f
}
```

## Visual Basic
```vb
Namespace Codeverter
    Public Class Foo
        Public Property Bar As String

        Public Sub Foo()
            ' // initialization here
        End Sub
    End Class
End Namespace
```