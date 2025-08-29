# Chain of Responsibility

O padrão Chain of Responsibility permite que um pedido seja processado por uma cadeia de objetos, onde cada objeto decide se processa o pedido ou o passa adiante.

## Exemplo 1: Validação de Documento

Imagine um sistema de validação de documentos, onde cada etapa verifica um critério diferente. Se um critério não for atendido, o documento é passado para o próximo validador.

```csharp
abstract class Validador {
    protected Validador sucessor;
    public void SetSucessor(Validador sucessor) => this.sucessor = sucessor;
    public abstract void Validar(Document doc);
}

class ValidadorFormato : Validador {
    public override void Validar(Document doc) {
        if (doc.FormatoValido()) {
            sucessor?.Validar(doc);
        } else {
            Console.WriteLine("Formato inválido");
        }
    }
}

class ValidadorAssinatura : Validador {
    public override void Validar(Document doc) {
        if (doc.AssinaturaValida()) {
            sucessor?.Validar(doc);
        } else {
            Console.WriteLine("Assinatura inválida");
        }
    }
}

class Document {
    public bool FormatoValido() => true;
    public bool AssinaturaValida() => false;
}

class Program {
    static void Main(string[] args) {
        var doc = new Document();
        var formato = new ValidadorFormato();
        var assinatura = new ValidadorAssinatura();
        formato.SetSucessor(assinatura);
        formato.Validar(doc);
        // Saída: "Assinatura inválida"
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Validador {
        +Validador sucessor
        +Validar(Document doc)
    }
    Validador <|-- ValidadorFormato
    Validador <|-- ValidadorAssinatura
    Validador o-- Validador : sucessor
```

## Exemplo 2: Processamento de Requisições Numéricas

Este exemplo é semelhante ao implementado no projeto. Cada handler processa um intervalo de valores e passa adiante se não puder tratar.

### Como usar no Main

```csharp
abstract class Handler {
    protected Handler sucessor;
    public void SetSucessor(Handler sucessor) => this.sucessor = sucessor;
    public abstract void HandleRequest(int request);
}

class HandlerMenor10 : Handler {
    public override void HandleRequest(int request) {
        if (request < 10)
            Console.WriteLine($"Menor que 10: {request}");
        else
            sucessor?.HandleRequest(request);
    }
}

class HandlerMenor20 : Handler {
    public override void HandleRequest(int request) {
        if (request < 20)
            Console.WriteLine($"Menor que 20: {request}");
        else
            sucessor?.HandleRequest(request);
    }
}

class Program {
    static void Main(string[] args) {
        var h1 = new HandlerMenor10();
        var h2 = new HandlerMenor20();
        h1.SetSucessor(h2);
        int[] requests = { 5, 12, 25 };
        foreach (var req in requests)
            h1.HandleRequest(req);
        // Saída:
        // Menor que 10: 5
        // Menor que 20: 12
        // (nada para 25)
    }
}
```

### Diagrama Mermaid
```mermaid
flowchart LR
    A[HandlerMenor10] --> B[HandlerMenor20] --> C[HandlerFinal]
```

## Vantagens
- Desacoplamento entre remetente e receptor
- Flexibilidade para alterar a cadeia
- Fácil extensão de novos handlers

## Quando usar?
- Quando há múltiplos objetos que podem processar uma requisição
- Quando se deseja evitar lógica condicional complexa

---

> Veja também o diagrama de classes em `ChainOfResponsibility.puml` para referência visual do padrão.
