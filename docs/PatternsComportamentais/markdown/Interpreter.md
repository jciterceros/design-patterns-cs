# Interpreter

O padrão Interpreter define uma representação para a gramática de uma linguagem e um interpretador que usa essa representação para interpretar sentenças dessa linguagem.

## Exemplo 1: Interpretação de Números Romanos

Este exemplo converte números romanos em inteiros usando uma cadeia de expressões.

```csharp
public class Contexto {
    public Contexto(string input) { Input = input; }
    public string Input { get; set; }
    public int Output { get; set; }
}

public abstract class Expressao {
    public abstract string Um();
    public abstract string Quatro();
    public abstract string Cinco();
    public abstract string Nove();
    public abstract int Multiplicar();
    public void Interpretador(Contexto contexto) {
        if (contexto.Input.Length == 0) return;
        if (contexto.Input.StartsWith(Nove())) {
            contexto.Output += 9 * Multiplicar();
            contexto.Input = contexto.Input[2..];
        } else if (contexto.Input.StartsWith(Quatro())) {
            contexto.Output += 4 * Multiplicar();
            contexto.Input = contexto.Input[2..];
        } else if (contexto.Input.StartsWith(Cinco())) {
            contexto.Output += 5 * Multiplicar();
            contexto.Input = contexto.Input[1..];
        }
        while (contexto.Input.StartsWith(Um())) {
            contexto.Output += 1 * Multiplicar();
            contexto.Input = contexto.Input[1..];
        }
    }
}

// Expressões para cada casa decimal
public class MilharesExpressao : Expressao {
    public override string Um() => "M";
    public override string Quatro() => " ";
    public override string Cinco() => " ";
    public override string Nove() => " ";
    public override int Multiplicar() => 1000;
}
public class CentenasExpressao : Expressao {
    public override string Um() => "C";
    public override string Quatro() => "CD";
    public override string Cinco() => "D";
    public override string Nove() => "CM";
    public override int Multiplicar() => 100;
}
public class DezenasExpressao : Expressao {
    public override string Um() => "X";
    public override string Quatro() => "XL";
    public override string Cinco() => "L";
    public override string Nove() => "XC";
    public override int Multiplicar() => 10;
}
public class UnidadeExpressao : Expressao {
    public override string Um() => "I";
    public override string Quatro() => "IV";
    public override string Cinco() => "V";
    public override string Nove() => "IX";
    public override int Multiplicar() => 1;
}

class Program {
    static void Main(string[] args) {
        string romano = "MCMXXVIII";
        var contexto = new Contexto(romano);
        var expressoes = new List<Expressao> {
            new MilharesExpressao(),
            new CentenasExpressao(),
            new DezenasExpressao(),
            new UnidadeExpressao()
        };
        foreach (var expressao in expressoes)
            expressao.Interpretador(contexto);
        Console.WriteLine($"{romano} == {contexto.Output}"); // MCMXXVIII == 1928
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Contexto {
        +Input: string
        +Output: int
    }
    class Expressao {
        +Um()
        +Quatro()
        +Cinco()
        +Nove()
        +Multiplicar()
        +Interpretador(Contexto)
    }
    Expressao <|-- MilharesExpressao
    Expressao <|-- CentenasExpressao
    Expressao <|-- DezenasExpressao
    Expressao <|-- UnidadeExpressao
    Contexto o-- Expressao
```

---

## Exemplo 2: Mini Linguagem de Operações Matemáticas

Neste exemplo, criamos uma linguagem simples para interpretar operações matemáticas básicas (+, -, *, /).

```csharp
public class MathContext {
    public string Expression { get; set; }
    public double Result { get; set; }
}

public interface IMathExpression {
    void Interpret(MathContext context);
}

public class AddExpression : IMathExpression {
    public void Interpret(MathContext context) {
        var parts = context.Expression.Split('+');
        if (parts.Length == 2)
            context.Result = double.Parse(parts[0]) + double.Parse(parts[1]);
    }
}
public class SubtractExpression : IMathExpression {
    public void Interpret(MathContext context) {
        var parts = context.Expression.Split('-');
        if (parts.Length == 2)
            context.Result = double.Parse(parts[0]) - double.Parse(parts[1]);
    }
}

class Program {
    static void Main(string[] args) {
        var context = new MathContext { Expression = "10+5" };
        var expr = new AddExpression();
        expr.Interpret(context);
        Console.WriteLine(context.Result); // 15

        context.Expression = "10-3";
        expr = new SubtractExpression();
        expr.Interpret(context);
        Console.WriteLine(context.Result); // 7
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class MathContext {
        +Expression: string
        +Result: double
    }
    class IMathExpression {
        +Interpret(MathContext)
    }
    class AddExpression
    class SubtractExpression
    IMathExpression <|.. AddExpression
    IMathExpression <|.. SubtractExpression
    MathContext o-- IMathExpression
```

---

## Vantagens
- Útil para interpretar linguagens ou expressões customizadas
- Fácil extensão para novas regras
- Desacopla gramática da lógica de interpretação

## Quando usar?
- Quando há uma linguagem a ser interpretada
- Para implementar tradutores, validadores ou avaliadores de expressões

---

> Veja também o diagrama de classes em `Interpreter.puml` para referência visual do padrão.
