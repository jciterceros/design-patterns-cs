# Mediator

O padrão Mediator centraliza a comunicação entre objetos, promovendo o baixo acoplamento e facilitando a manutenção do sistema.

## Exemplo 1: Chat Simples entre Usuários

Neste exemplo, um mediador gerencia a troca de mensagens entre usuários.

```csharp
public abstract class ChatMediator {
    public abstract void Send(string message, User user);
}

public class ConcreteChatMediator : ChatMediator {
    private List<User> users = new List<User>();
    public void Register(User user) => users.Add(user);
    public override void Send(string message, User sender) {
        foreach (var user in users)
            if (user != sender)
                user.Receive(message);
    }
}

public class User {
    private ChatMediator mediator;
    public string Name { get; }
    public User(string name, ChatMediator mediator) {
        Name = name;
        this.mediator = mediator;
        (mediator as ConcreteChatMediator)?.Register(this);
    }
    public void Send(string message) {
        mediator.Send(message, this);
    }
    public void Receive(string message) {
        Console.WriteLine($"{Name} recebeu: {message}");
    }
}

class Program {
    static void Main(string[] args) {
        var mediator = new ConcreteChatMediator();
        var u1 = new User("Alice", mediator);
        var u2 = new User("Bob", mediator);
        u1.Send("Oi Bob!");
        u2.Send("Oi Alice!");
        // Saída:
        // Bob recebeu: Oi Bob!
        // Alice recebeu: Oi Alice!
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class ChatMediator {
        +Send(string, User)
    }
    class ConcreteChatMediator {
        +Register(User)
        +Send(string, User)
    }
    class User {
        +Name
        +Send(string)
        +Receive(string)
    }
    ChatMediator <|-- ConcreteChatMediator
    User o-- ChatMediator
    ConcreteChatMediator o-- User
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o Mediator gerencia a comunicação entre colegas, evitando dependências diretas.

```csharp
public abstract class Mediador {
    public abstract void Enviar(string mensagem, Colega colega);
}

public class MediadorConcreto : Mediador {
    public ColegaConcreto1 Colega1 { private get; set; }
    public ColegaConcreto2 Colega2 { private get; set; }
    public override void Enviar(string mensagem, Colega colega) {
        if (colega == Colega1)
            Colega2.Notificar(mensagem);
        else
            Colega1.Notificar(mensagem);
    }
}

public abstract class Colega {
    protected Mediador mediador;
    public Colega(Mediador mediador) { this.mediador = mediador; }
}

public class ColegaConcreto1 : Colega {
    public ColegaConcreto1(Mediador mediador) : base(mediador) {}
    public void Enviar(string mensagem) { mediador.Enviar(mensagem, this); }
    public void Notificar(string mensagem) { Console.WriteLine($"Mensagem do Colega 1: {mensagem}"); }
}

public class ColegaConcreto2 : Colega {
    public ColegaConcreto2(Mediador mediador) : base(mediador) {}
    public void Enviar(string mensagem) { mediador.Enviar(mensagem, this); }
    public void Notificar(string mensagem) { Console.WriteLine($"Mensagem do Colega 2: {mensagem}"); }
}

class Program {
    static void Main(string[] args) {
        var m = new MediadorConcreto();
        var c1 = new ColegaConcreto1(m);
        var c2 = new ColegaConcreto2(m);
        m.Colega1 = c1;
        m.Colega2 = c2;
        c1.Enviar("Como você está?");
        c2.Enviar("Bem, obrigado!");
        // Saída:
        // Mensagem do Colega 2: Como você está?
        // Mensagem do Colega 1: Bem, obrigado!
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Mediador {
        +Enviar(string, Colega)
    }
    class MediadorConcreto {
        +Colega1
        +Colega2
        +Enviar(string, Colega)
    }
    class Colega {
        +Colega(Mediador)
    }
    class ColegaConcreto1 {
        +ColegaConcreto1(Mediador)
        +Enviar(string)
        +Notificar(string)
    }
    class ColegaConcreto2 {
        +ColegaConcreto2(Mediador)
        +Enviar(string)
        +Notificar(string)
    }
    Mediador <|-- MediadorConcreto
    Colega <|-- ColegaConcreto1
    Colega <|-- ColegaConcreto2
    Colega o-- Mediador
    MediadorConcreto o-- ColegaConcreto1
    MediadorConcreto o-- ColegaConcreto2
```

---

## Vantagens
- Reduz o acoplamento entre objetos
- Centraliza a comunicação
- Facilita manutenção e extensão

## Quando usar?
- Quando há muitos objetos interagindo entre si
- Para evitar dependências diretas entre objetos

---

> Veja também o diagrama de classes em `Mediator.puml` para referência visual do padrão.
