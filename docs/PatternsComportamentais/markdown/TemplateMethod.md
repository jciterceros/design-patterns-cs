# Template Method

O padrão Template Method define o esqueleto de um algoritmo em uma operação, delegando alguns passos para subclasses. Permite que subclasses redefinam certos passos do algoritmo sem alterar sua estrutura.

## Exemplo 1: Relatório de Funcionários

Neste exemplo, o método `GerarRelatorio` define o fluxo do relatório, mas cada tipo de funcionário implementa detalhes específicos.

```csharp
public abstract class RelatorioFuncionario {
    public void GerarRelatorio() {
        Cabecalho();
        Corpo();
        Rodape();
        Console.WriteLine();
    }
    protected abstract void Cabecalho();
    protected abstract void Corpo();
    protected virtual void Rodape() {
        Console.WriteLine("Rodapé padrão");
    }
}

public class RelatorioGerente : RelatorioFuncionario {
    protected override void Cabecalho() {
        Console.WriteLine("Relatório do Gerente");
    }
    protected override void Corpo() {
        Console.WriteLine("Dados do gerente...");
    }
}

public class RelatorioDesenvolvedor : RelatorioFuncionario {
    protected override void Cabecalho() {
        Console.WriteLine("Relatório do Desenvolvedor");
    }
    protected override void Corpo() {
        Console.WriteLine("Dados do desenvolvedor...");
    }
    protected override void Rodape() {
        Console.WriteLine("Rodapé customizado para desenvolvedor");
    }
}

class Program {
    static void Main(string[] args) {
        RelatorioFuncionario gerente = new RelatorioGerente();
        gerente.GerarRelatorio();
        RelatorioFuncionario dev = new RelatorioDesenvolvedor();
        dev.GerarRelatorio();
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class RelatorioFuncionario {
        +GerarRelatorio()
        +Cabecalho()
        +Corpo()
        +Rodape()
    }
    class RelatorioGerente
    class RelatorioDesenvolvedor
    RelatorioFuncionario <|-- RelatorioGerente
    RelatorioFuncionario <|-- RelatorioDesenvolvedor
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o método `TemplateMethod` define o fluxo, e as subclasses implementam operações primitivas.

```csharp
public abstract class AbstractClass {
    public abstract void PrimitveOperation1();
    public abstract void PrimitveOperation2();
    public void TemplateMethod() {
        PrimitveOperation1();
        PrimitveOperation2();
        Console.WriteLine();
    }
}

public class ConcreteClassA : AbstractClass {
    public override void PrimitveOperation1() {
        Console.WriteLine("ConcreteClassA.PrimitveOperation1()");
    }
    public override void PrimitveOperation2() {
        Console.WriteLine("ConcreteClassA.PrimitveOperation2()");
    }
}

public class ConcreteClassB : AbstractClass {
    public override void PrimitveOperation1() {
        Console.WriteLine("ConcreteClassB.PrimitveOperation1()");
    }
    public override void PrimitveOperation2() {
        Console.WriteLine("ConcreteClassB.PrimitveOperation2()");
    }
}

class Program {
    static void Main(string[] args) {
        AbstractClass abstrata_a = new ConcreteClassA();
        abstrata_a.TemplateMethod();
        AbstractClass abstrata_b = new ConcreteClassB();
        abstrata_b.TemplateMethod();
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class AbstractClass {
        +PrimitveOperation1()
        +PrimitveOperation2()
        +TemplateMethod()
    }
    class ConcreteClassA
    class ConcreteClassB
    AbstractClass <|-- ConcreteClassA
    AbstractClass <|-- ConcreteClassB
```

---

## Vantagens
- Permite reutilização de código base
- Facilita extensão de algoritmos
- Garante estrutura fixa do algoritmo

## Quando usar?
- Quando algoritmos possuem estrutura comum com variações em etapas
- Para evitar duplicação de lógica

---

> Veja também o diagrama de classes em `TemplateMethod.puml` para referência visual do padrão.
