# Strategy

O padrão Strategy permite definir uma família de algoritmos, encapsulá-los e torná-los intercambiáveis. O algoritmo pode variar independentemente dos clientes que o utilizam.

## Exemplo 1: Calculadora de Descontos

Neste exemplo, diferentes estratégias de desconto podem ser aplicadas a um valor.

```csharp
public abstract class DiscountStrategy {
    public abstract double ApplyDiscount(double value);
}

public class NoDiscount : DiscountStrategy {
    public override double ApplyDiscount(double value) => value;
}

public class PercentageDiscount : DiscountStrategy {
    private double percent;
    public PercentageDiscount(double percent) { this.percent = percent; }
    public override double ApplyDiscount(double value) => value * (1 - percent);
}

public class DiscountCalculator {
    private DiscountStrategy strategy;
    public void SetStrategy(DiscountStrategy strategy) { this.strategy = strategy; }
    public double Calculate(double value) => strategy.ApplyDiscount(value);
}

class Program {
    static void Main(string[] args) {
        var calc = new DiscountCalculator();
        calc.SetStrategy(new NoDiscount());
        Console.WriteLine(calc.Calculate(100)); // 100
        calc.SetStrategy(new PercentageDiscount(0.2));
        Console.WriteLine(calc.Calculate(100)); // 80
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class DiscountStrategy {
        +ApplyDiscount(double)
    }
    class NoDiscount
    class PercentageDiscount {
        -percent: double
    }
    class DiscountCalculator {
        +SetStrategy(DiscountStrategy)
        +Calculate(double)
    }
    DiscountStrategy <|-- NoDiscount
    DiscountStrategy <|-- PercentageDiscount
    DiscountCalculator o-- DiscountStrategy
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, diferentes estratégias de ordenação podem ser aplicadas a uma lista.

```csharp
public abstract class SortStrategy {
    public abstract void Sort(List<string> list);
}

public class QuickSort : SortStrategy {
    public override void Sort(List<string> list) {
        list.Sort();
        Console.WriteLine("Quick Sorted list");
    }
}

public class ShellSort : SortStrategy {
    public override void Sort(List<string> list) {
        int n = list.Count;
        int gap = n / 2;
        while (gap > 0) {
            for (int i = gap; i < n; i++) {
                string temp = list[i];
                int j = i;
                while (j >= gap && string.Compare(list[j - gap], temp) > 0) {
                    list[j] = list[j - gap];
                    j -= gap;
                }
                list[j] = temp;
            }
            gap /= 2;
        }
        Console.WriteLine("Shell Sorted list!");
    }
}

public class MergeSort : SortStrategy {
    public override void Sort(List<string> list) {
        if (list.Count <= 1) return;
        var sorted = MergeSortRecursive(list);
        for (int i = 0; i < list.Count; i++)
            list[i] = sorted[i];
        Console.WriteLine("Merge Sorted list");
    }

    private List<string> MergeSortRecursive(List<string> list) {
        if (list.Count <= 1) return new List<string>(list);
        int mid = list.Count / 2;
        var left = MergeSortRecursive(list.GetRange(0, mid));
        var right = MergeSortRecursive(list.GetRange(mid, list.Count - mid));
        return Merge(left, right);
    }

    private List<string> Merge(List<string> left, List<string> right) {
        var result = new List<string>();
        int i = 0, j = 0;
        while (i < left.Count && j < right.Count) {
            if (string.Compare(left[i], right[j]) <= 0)
                result.Add(left[i++]);
            else
                result.Add(right[j++]);
        }
        while (i < left.Count) result.Add(left[i++]);
        while (j < right.Count) result.Add(right[j++]);
        return result;
    }
}

public class SortedList {
    private List<string> _list = new List<string>();
    private SortStrategy _sortStrategy;
    public void SetSortStategy(SortStrategy sortStrategy) { _sortStrategy = sortStrategy; }
    public void Add(string name) { _list.Add(name); }
    public void Sort() {
        _sortStrategy.Sort(_list);
        foreach (string name in _list) Console.WriteLine($" {name}\n");
    }
}

class Program {
    static void Main(string[] args) {
        var studentRecords = new SortedList();
        studentRecords.Add("Rodrigo");
        studentRecords.Add("Maria");
        studentRecords.Add("João");
        studentRecords.Add("Carlos");
        studentRecords.Add("Ana");
        studentRecords.SetSortStategy(new QuickSort());
        studentRecords.Sort();
        studentRecords.SetSortStategy(new ShellSort());
        studentRecords.Sort();
        studentRecords.SetSortStategy(new MergeSort());
        studentRecords.Sort();
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class SortStrategy {
        +Sort(List<string>)
    }
    class QuickSort
    class ShellSort
    class MergeSort
    class SortedList {
        -_list: List<string>
        -_sortStrategy: SortStrategy
        +SetSortStategy(SortStrategy)
        +Add(string)
        +Sort()
    }
    SortStrategy <|-- QuickSort
    SortStrategy <|-- ShellSort
    SortStrategy <|-- MergeSort
    SortedList o-- SortStrategy
```

---

## Vantagens
- Permite trocar algoritmos em tempo de execução
- Facilita a extensão de novos algoritmos
- Elimina grandes estruturas condicionais

## Quando usar?
- Quando há várias formas de realizar uma operação
- Para evitar lógica condicional complexa

---

> Veja também o diagrama de classes em `Strategy.puml` para referência visual do padrão.
