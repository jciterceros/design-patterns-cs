# Iterator

O padrão Iterator permite percorrer uma coleção de objetos sem expor sua representação interna. Ele desacopla a lógica de iteração da estrutura da coleção.

## Exemplo 1: Iterador Personalizado para Coleção

Neste exemplo, criamos uma coleção personalizada e um iterador para percorrê-la.

```csharp
public abstract class Iterator {
    public abstract object First();
    public abstract object Next();
    public abstract bool IsDone();
    public abstract object CurrentItem();
}

public abstract class Aggregate {
    public abstract Iterator CreateIterator();
}

public class CustomAggregate : Aggregate {
    private List<string> _items = new List<string>();
    public override Iterator CreateIterator() => new CustomIterator(this);
    public int Count => _items.Count;
    public string this[int index] {
        get => _items[index];
        set {
            if (index < _items.Count) _items[index] = value;
            else _items.Add(value);
        }
    }
}

public class CustomIterator : Iterator {
    private CustomAggregate _aggregate;
    private int _current = 0;
    public CustomIterator(CustomAggregate aggregate) { _aggregate = aggregate; }
    public override object First() => _aggregate[0];
    public override object Next() {
        object ret = null;
        if (_current < _aggregate.Count - 1)
            ret = _aggregate[++_current];
        return ret;
    }
    public override bool IsDone() => _current >= _aggregate.Count;
    public override object CurrentItem() => _aggregate[_current];
}

class Program {
    static void Main(string[] args) {
        var a = new CustomAggregate();
        a[0] = "A";
        a[1] = "B";
        a[2] = "C";
        Iterator i = a.CreateIterator();
        Console.WriteLine("Iterando:");
        object item = i.First();
        while (item != null) {
            Console.WriteLine(item);
            item = i.Next();
        }
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Iterator {
        +First()
        +Next()
        +IsDone()
        +CurrentItem()
    }
    class Aggregate {
        +CreateIterator()
    }
    class CustomAggregate {
        +Count
        +this[int]
        +CreateIterator()
    }
    class CustomIterator {
        +CustomIterator(CustomAggregate)
        +First()
        +Next()
        +IsDone()
        +CurrentItem()
    }
    Aggregate <|-- CustomAggregate
    Iterator <|-- CustomIterator
    CustomAggregate o-- CustomIterator
    CustomIterator o-- CustomAggregate
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o padrão Iterator é usado para percorrer uma coleção de itens de forma desacoplada.

```csharp
public abstract class Iterator {
    public abstract object First();
    public abstract object Next();
    public abstract bool IsDone();
    public abstract object CurrentItem();
}

public abstract class Aggregate {
    public abstract Iterator CreateIterator();
}

public class ConcretAggregate : Aggregate {
    private ArrayList _items = new ArrayList();
    public override Iterator CreateIterator() => new ConcretIterator(this);
    public int Count => _items.Count;
    public object this[int index] {
        get => _items[index];
        set => _items.Insert(index, value);
    }
}

public class ConcretIterator : Iterator {
    private ConcretAggregate _aggregate;
    private int _current = 0;
    public ConcretIterator(ConcretAggregate aggregate) { _aggregate = aggregate; }
    public override object First() => _aggregate[0];
    public override object Next() {
        object ret = null;
        if (_current < _aggregate.Count - 1)
            ret = _aggregate[++_current];
        return ret;
    }
    public override bool IsDone() => _current >= _aggregate.Count;
    public override object CurrentItem() => _aggregate[_current];
}

class Program {
    static void Main(string[] args) {
        var a = new ConcretAggregate();
        a[0] = "Item A";
        a[1] = "Item B";
        a[2] = "Item C";
        a[3] = "Item D";
        Iterator i = a.CreateIterator();
        Console.WriteLine("Iterando com a coleção:");
        object item = i.First();
        while (item != null) {
            Console.WriteLine(item);
            item = i.Next();
        }
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Iterator {
        +First()
        +Next()
        +IsDone()
        +CurrentItem()
    }
    class Aggregate {
        +CreateIterator()
    }
    class ConcretAggregate {
        +Count
        +this[int]
        +CreateIterator()
    }
    class ConcretIterator {
        +ConcretIterator(ConcretAggregate)
        +First()
        +Next()
        +IsDone()
        +CurrentItem()
    }
    Aggregate <|-- ConcretAggregate
    Iterator <|-- ConcretIterator
    ConcretAggregate o-- ConcretIterator
    ConcretIterator o-- ConcretAggregate
```

---

## Vantagens
- Permite percorrer coleções sem expor detalhes internos
- Facilita a implementação de diferentes tipos de iteração
- Desacopla a lógica de iteração da estrutura da coleção

## Quando usar?
- Quando é necessário percorrer coleções de forma flexível
- Para implementar múltiplos tipos de iteradores

---

> Veja também o diagrama de classes em `Iterator.puml` para referência visual do padrão.
