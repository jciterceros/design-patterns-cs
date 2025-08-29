# Facade

O padrão Facade fornece uma interface simplificada para um conjunto de interfaces de um subsistema, facilitando o uso e reduzindo o acoplamento.

## Exemplo 1: Facade para Sistema Bancário

Neste exemplo, o Facade simplifica operações bancárias envolvendo múltiplos subsistemas.

```csharp
public class ContaCorrente {
    public void Depositar(double valor) => Console.WriteLine($"Depositado: {valor}");
    public void Sacar(double valor) => Console.WriteLine($"Sacado: {valor}");
}

public class CartaoCredito {
    public void PagarFatura(double valor) => Console.WriteLine($"Fatura paga: {valor}");
}

public class Seguranca {
    public void ValidarUsuario(string usuario) => Console.WriteLine($"Usuário validado: {usuario}");
}

public class BancoFacade {
    private ContaCorrente conta = new ContaCorrente();
    private CartaoCredito cartao = new CartaoCredito();
    private Seguranca seguranca = new Seguranca();
    public void Depositar(string usuario, double valor) {
        seguranca.ValidarUsuario(usuario);
        conta.Depositar(valor);
    }
    public void PagarFatura(string usuario, double valor) {
        seguranca.ValidarUsuario(usuario);
        cartao.PagarFatura(valor);
    }
}

class Program {
    static void Main(string[] args) {
        var banco = new BancoFacade();
        banco.Depositar("João", 1000);
        banco.PagarFatura("João", 500);
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class ContaCorrente {
        +Depositar(double)
        +Sacar(double)
    }
    class CartaoCredito {
        +PagarFatura(double)
    }
    class Seguranca {
        +ValidarUsuario(string)
    }
    class BancoFacade {
        +Depositar(string, double)
        +PagarFatura(string, double)
    }
    BancoFacade o-- ContaCorrente
    BancoFacade o-- CartaoCredito
    BancoFacade o-- Seguranca
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o Facade simplifica o uso de três subsistemas.

```csharp
public class SubSistemaUm {
    public void MetodoUm() { Console.WriteLine("Método do Subsistema Um"); }
}

public class SubSistemaDois {
    public void MetodoDois() { Console.WriteLine("Método do Subsistema Dois"); }
}

public class SubSistemaTres {
    public void MetodoTres() { Console.WriteLine("Método do Subsistema Tres"); }
}

public class Facade {
    private SubSistemaUm um = new SubSistemaUm();
    private SubSistemaDois dois = new SubSistemaDois();
    private SubSistemaTres tres = new SubSistemaTres();
    public void MetodoA() {
        Console.WriteLine("\nMétodoA() -----");
        dois.MetodoDois();
        tres.MetodoTres();
    }
    public void MetodoB() {
        Console.WriteLine("\nMétodoB() -----");
        um.MetodoUm();
        tres.MetodoTres();
    }
}

class Program {
    static void Main(string[] args) {
        var facade = new Facade();
        facade.MetodoA();
        facade.MetodoB();
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Facade {
        +MetodoA()
        +MetodoB()
    }
    class SubSistemaUm {
        +MetodoUm()
    }
    class SubSistemaDois {
        +MetodoDois()
    }
    class SubSistemaTres {
        +MetodoTres()
    }
    Facade o-- SubSistemaUm
    Facade o-- SubSistemaDois
    Facade o-- SubSistemaTres
```

---

## Vantagens
- Simplifica o uso de subsistemas complexos
- Reduz o acoplamento entre cliente e subsistemas
- Facilita manutenção e evolução

## Quando usar?
- Quando há muitos subsistemas complexos
- Para fornecer uma interface única e simples

---

> Veja também o diagrama de classes em `Facade.puml` para referência visual do padrão.
