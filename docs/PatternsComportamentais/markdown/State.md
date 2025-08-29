# State

O padrão State permite que um objeto altere seu comportamento quando seu estado interno muda. O objeto parecerá ter mudado sua classe.

## Exemplo 1: Máquina de Café com Estados

Neste exemplo, uma máquina de café muda de estado conforme o ciclo de preparo.

```csharp
public abstract class CoffeeState {
    public abstract void Handle(CoffeeContext context);
}

public class GrindingState : CoffeeState {
    public override void Handle(CoffeeContext context) {
        Console.WriteLine("Moendo café...");
        context.State = new BrewingState();
    }
}

public class BrewingState : CoffeeState {
    public override void Handle(CoffeeContext context) {
        Console.WriteLine("Preparando café...");
        context.State = new ReadyState();
    }
}

public class ReadyState : CoffeeState {
    public override void Handle(CoffeeContext context) {
        Console.WriteLine("Café pronto!");
    }
}

public class CoffeeContext {
    public CoffeeState State { get; set; }
    public CoffeeContext(CoffeeState state) { State = state; }
    public void Request() { State.Handle(this); }
}

class Program {
    static void Main(string[] args) {
        var context = new CoffeeContext(new GrindingState());
        context.Request(); // Moendo café...
        context.Request(); // Preparando café...
        context.Request(); // Café pronto!
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class CoffeeState {
        +Handle(CoffeeContext)
    }
    class GrindingState
    class BrewingState
    class ReadyState
    class CoffeeContext {
        +State
        +Request()
    }
    CoffeeState <|-- GrindingState
    CoffeeState <|-- BrewingState
    CoffeeState <|-- ReadyState
    CoffeeContext o-- CoffeeState
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o objeto muda de estado alternando entre `ConcreteStateA` e `ConcreteStateB`.

```csharp
public abstract class State {
    public abstract void Handle(Context context);
}

public class ConcreteStateA : State {
    public override void Handle(Context context) {
        context.State = new ConcreteStateB();
    }
}

public class ConcreteStateB : State {
    public override void Handle(Context context) {
        context.State = new ConcreteStateA();
    }
}

public class Context {
    private State _state;
    public State State {
        get => _state;
        set {
            _state = value;
            Console.WriteLine($"Estado: {_state.GetType().Name}");
        }
    }
    public Context(State state) { _state = state; }
    public void Request() { _state.Handle(this); }
}

class Program {
    static void Main(string[] args) {
        var c = new Context(new ConcreteStateA());
        c.Request(); // Estado: ConcreteStateB
        c.Request(); // Estado: ConcreteStateA
        c.Request(); // Estado: ConcreteStateB
        c.Request(); // Estado: ConcreteStateA
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class State {
        +Handle(Context)
    }
    class ConcreteStateA
    class ConcreteStateB
    class Context {
        +State
        +Request()
    }
    State <|-- ConcreteStateA
    State <|-- ConcreteStateB
    Context o-- State
```

---

## Vantagens
- Permite alterar o comportamento de um objeto em tempo de execução
- Facilita a manutenção e extensão de estados
- Elimina grandes estruturas condicionais

## Quando usar?
- Quando o comportamento depende do estado
- Para evitar lógica condicional complexa

---

> Veja também o diagrama de classes em `State.puml` para referência visual do padrão.
