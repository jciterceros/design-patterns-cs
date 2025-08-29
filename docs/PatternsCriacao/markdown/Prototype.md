# Prototype

O padrão Prototype permite criar novos objetos copiando uma instância existente, facilitando a criação de objetos complexos ou com muitos parâmetros.

## Exemplo 1: Clonagem de Documentos

Neste exemplo, um documento pode ser clonado para criar uma cópia independente.

```csharp
public interface IDocumento {
    IDocumento Clone();
}

public class Documento : IDocumento {
    public string Titulo { get; set; }
    public string Conteudo { get; set; }
    public IDocumento Clone() {
        return (IDocumento)this.MemberwiseClone();
    }
}

class Program {
    static void Main(string[] args) {
        var doc1 = new Documento { Titulo = "Relatório", Conteudo = "Dados do mês" };
        var doc2 = (Documento)doc1.Clone();
        doc2.Titulo = "Relatório Clonado";
        Console.WriteLine(doc1.Titulo); // Relatório
        Console.WriteLine(doc2.Titulo); // Relatório Clonado
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class IDocumento {
        +Clone()
    }
    class Documento {
        +Titulo
        +Conteudo
        +Clone()
    }
    IDocumento <|.. Documento
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, funcionários podem ser clonados para criar novas instâncias com base em um protótipo.

```csharp
public interface IFuncionario {
    IFuncionario Clone();
}

public class FuncionarioPermanente : IFuncionario {
    public string Nome { get; set; }
    public int Idade { get; set; }
    public string Tipo { get; set; }
    public IFuncionario Clone() {
        return (IFuncionario)this.MemberwiseClone();
    }
}

public class FuncionarioTemporario : IFuncionario {
    public string Nome { get; set; }
    public int Idade { get; set; }
    public string Tipo { get; set; }
    public IFuncionario Clone() {
        return (IFuncionario)this.MemberwiseClone();
    }
}

class Program {
    static void Main(string[] args) {
        var func_permanente = new FuncionarioPermanente {
            Nome = "João",
            Idade = 30,
            Tipo = "Permanente"
        };
        var clone_func_permanente = (FuncionarioPermanente)func_permanente.Clone();
        clone_func_permanente.Nome = "Carlos";
        clone_func_permanente.Idade = 40;
        Console.WriteLine("Detalhes do funcionário Permanente:");
        Console.WriteLine($"Nome: {func_permanente.Nome} \nIdade: {func_permanente.Idade} \nTipo: {func_permanente.Tipo}");
        Console.WriteLine("\nDetalhes do funcionário Permanente Clonado:");
        Console.WriteLine($"Nome: {clone_func_permanente.Nome} \nIdade: {clone_func_permanente.Idade} \nTipo: {clone_func_permanente.Tipo}");
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class IFuncionario {
        +Clone()
    }
    class FuncionarioPermanente {
        +Nome
        +Idade
        +Tipo
        +Clone()
    }
    class FuncionarioTemporario {
        +Nome
        +Idade
        +Tipo
        +Clone()
    }
    IFuncionario <|.. FuncionarioPermanente
    IFuncionario <|.. FuncionarioTemporario
```

---

## Vantagens
- Criação rápida de objetos complexos
- Permite copiar objetos sem depender de suas classes
- Facilita a configuração de objetos padrão

## Quando usar?
- Quando objetos precisam ser copiados ou configurados a partir de um protótipo
- Para evitar repetição de código de inicialização

---

> Veja também o diagrama de classes em `Prototype.puml` para referência visual do padrão.
