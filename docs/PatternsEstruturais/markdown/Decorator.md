# Decorator

O padrão Decorator permite adicionar funcionalidades a objetos de forma flexível, sem alterar sua estrutura original. Ele envolve o objeto original com um "decorador" que adiciona comportamentos.

## Exemplo 1: Mensagens Decoradas

Neste exemplo, decoradores adicionam funcionalidades a uma mensagem simples.

```csharp
public abstract class Mensagem {
    public abstract string Texto();
}

public class MensagemSimples : Mensagem {
    private string conteudo;
    public MensagemSimples(string conteudo) { this.conteudo = conteudo; }
    public override string Texto() => conteudo;
}

public abstract class MensagemDecorator : Mensagem {
    protected Mensagem mensagem;
    public MensagemDecorator(Mensagem mensagem) { this.mensagem = mensagem; }
}

public class MensagemComData : MensagemDecorator {
    public MensagemComData(Mensagem mensagem) : base(mensagem) {}
    public override string Texto() => $"[{DateTime.Now}] {mensagem.Texto()}";
}

public class MensagemComUsuario : MensagemDecorator {
    private string usuario;
    public MensagemComUsuario(Mensagem mensagem, string usuario) : base(mensagem) { this.usuario = usuario; }
    public override string Texto() => $"{usuario}: {mensagem.Texto()}";
}

class Program {
    static void Main(string[] args) {
        Mensagem msg = new MensagemSimples("Olá!");
        msg = new MensagemComData(msg);
        msg = new MensagemComUsuario(msg, "João");
        Console.WriteLine(msg.Texto());
        // Saída: João: [data/hora] Olá!
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Mensagem {
        +Texto()
    }
    class MensagemSimples
    class MensagemDecorator {
        -mensagem: Mensagem
        +MensagemDecorator(Mensagem)
    }
    class MensagemComData
    class MensagemComUsuario {
        -usuario: string
    }
    Mensagem <|-- MensagemSimples
    Mensagem <|-- MensagemDecorator
    MensagemDecorator <|-- MensagemComData
    MensagemDecorator <|-- MensagemComUsuario
    MensagemDecorator o-- Mensagem
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, decoradores adicionam funcionalidades de empréstimo a itens de biblioteca.

```csharp
public abstract class ItemBiblioteca {
    public int NumeroCopias { get; set; }
    public abstract void Exibe();
}

public class Livro : ItemBiblioteca {
    public string Autor { get; set; }
    public string Titulo { get; set; }
    public Livro(string autor, string titulo, int numeroCopias) {
        Autor = autor;
        Titulo = titulo;
        NumeroCopias = numeroCopias;
    }
    public override void Exibe() {
        Console.WriteLine($"Livro: {Titulo} por {Autor} - Cópias: {NumeroCopias}");
    }
}

public class Video : ItemBiblioteca {
    public string Diretor { get; set; }
    public string Titulo { get; set; }
    public int MinutosDuracao { get; set; }
    public Video(string diretor, string titulo, int minutosDuracao, int numeroCopias) {
        Diretor = diretor;
        Titulo = titulo;
        MinutosDuracao = minutosDuracao;
        NumeroCopias = numeroCopias;
    }
    public override void Exibe() {
        Console.WriteLine($"Vídeo: {Titulo} por {Diretor} - Duração: {MinutosDuracao} - Cópias: {NumeroCopias}");
    }
}

public class Decorator : ItemBiblioteca {
    protected ItemBiblioteca itemBiblioteca;
    public Decorator(ItemBiblioteca itemBiblioteca) { this.itemBiblioteca = itemBiblioteca; }
    public override void Exibe() { itemBiblioteca.Exibe(); }
}

public class Emprestado : Decorator {
    protected List<string> emprestados = new List<string>();
    public Emprestado(ItemBiblioteca itemBiblioteca) : base(itemBiblioteca) {}
    public void EmprestarItem(string nome) {
        emprestados.Add(nome);
        itemBiblioteca.NumeroCopias--;
    }
    public void DevolverItem(string nome) {
        emprestados.Remove(nome);
        itemBiblioteca.NumeroCopias++;
    }
    public override void Exibe() {
        base.Exibe();
        foreach (var item in emprestados) Console.WriteLine($"Emprestado: {item}");
    }
}

class Program {
    static void Main(string[] args) {
        var livro = new Livro("João", "João e o pé de Feijão", 10);
        livro.Exibe();
        var video = new Video("Rodrigo", "Aulas avançadas", 25, 3);
        video.Exibe();
        var emprestado = new Emprestado(video);
        emprestado.EmprestarItem("Carlos");
        emprestado.EmprestarItem("Maria");
        emprestado.Exibe();
        emprestado.DevolverItem("Carlos");
        emprestado.Exibe();
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class ItemBiblioteca {
        +NumeroCopias
        +Exibe()
    }
    class Livro {
        +Autor
        +Titulo
        +Exibe()
    }
    class Video {
        +Diretor
        +Titulo
        +MinutosDuracao
        +Exibe()
    }
    class Decorator {
        -itemBiblioteca: ItemBiblioteca
        +Decorator(ItemBiblioteca)
        +Exibe()
    }
    class Emprestado {
        -emprestados: List<string>
        +EmprestarItem(string)
        +DevolverItem(string)
        +Exibe()
    }
    ItemBiblioteca <|-- Livro
    ItemBiblioteca <|-- Video
    ItemBiblioteca <|-- Decorator
    Decorator <|-- Emprestado
    Decorator o-- ItemBiblioteca
```
---

## Vantagens
- Permite adicionar funcionalidades sem alterar o objeto original
- Facilita extensão de comportamentos
- Mantém o princípio aberto/fechado

## Quando usar?
- Para adicionar funcionalidades de forma flexível
- Quando não é possível modificar a classe original

---

> Veja também o diagrama de classes em `Decorator.puml` para referência visual do padrão.
