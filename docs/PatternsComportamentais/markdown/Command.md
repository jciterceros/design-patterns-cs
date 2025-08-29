# Command

O padrão Command encapsula uma solicitação como um objeto, permitindo parametrizar clientes com diferentes solicitações, enfileirar ou registrar solicitações e suportar operações de desfazer.

## Exemplo 1: Controle Remoto Simples

Neste exemplo, um controle remoto pode executar comandos diferentes, como ligar ou desligar uma luz. Cada ação é encapsulada em um comando.

```csharp
public interface ICommand {
    void Execute();
}

public class Light {
    public void On() => Console.WriteLine("Luz ligada");
    public void Off() => Console.WriteLine("Luz desligada");
}

public class LightOnCommand : ICommand {
    private Light light;
    public LightOnCommand(Light light) { this.light = light; }
    public void Execute() { light.On(); }
}

public class LightOffCommand : ICommand {
    private Light light;
    public LightOffCommand(Light light) { this.light = light; }
    public void Execute() { light.Off(); }
}

public class RemoteControl {
    public ICommand Command { get; set; }
    public void PressButton() { Command.Execute(); }
}

class Program {
    static void Main(string[] args) {
        var light = new Light();
        var onCommand = new LightOnCommand(light);
        var offCommand = new LightOffCommand(light);
        var remote = new RemoteControl();
        remote.Command = onCommand;
        remote.PressButton(); // Luz ligada
        remote.Command = offCommand;
        remote.PressButton(); // Luz desligada
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class ICommand {
        +Execute()
    }
    class Light {
        +On()
        +Off()
    }
    class LightOnCommand
    class LightOffCommand
    class RemoteControl {
        +Command
        +PressButton()
    }
    ICommand <|.. LightOnCommand
    ICommand <|.. LightOffCommand
    LightOnCommand o-- Light
    LightOffCommand o-- Light
    RemoteControl o-- ICommand
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o padrão Command é usado para encapsular uma ação (método do Receiver) e permitir que o Invoker execute comandos sem conhecer os detalhes da ação.

```csharp
public abstract class Command {
    protected Receiver receiver;
    protected Command(Receiver receiver) { this.receiver = receiver; }
    public abstract void Execute();
}

public class ConcreteCommand : Command {
    public ConcreteCommand(Receiver receiver) : base(receiver) {}
    public override void Execute() { receiver.Action(); }
}

public class Receiver {
    public void Action() { Console.WriteLine("Chamando o Receiver.Action()"); }
}

public class Invoker {
    public Command command { private get; set; }
    public void ExecuteCommand() { command.Execute(); }
}

class Program {
    static void Main(string[] args) {
        var receiver = new Receiver();
        var command = new ConcreteCommand(receiver);
        var invoker = new Invoker();
        invoker.command = command;
        invoker.ExecuteCommand(); // Chamando o Receiver.Action()
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Command {
        +Execute()
    }
    class ConcreteCommand
    class Receiver {
        +Action()
    }
    class Invoker {
        +command
        +ExecuteCommand()
    }
    Command <|-- ConcreteCommand
    ConcreteCommand o-- Receiver
    Invoker o-- Command
```

---

## Vantagens
- Desacopla o objeto que invoca a operação do objeto que a executa
- Permite implementar filas de comandos, desfazer/refazer
- Facilita a extensão de novos comandos

## Quando usar?
- Para parametrizar objetos com operações
- Para implementar histórico de operações (desfazer/refazer)
- Para desacoplar remetente e receptor

---

> Veja também o diagrama de classes em `Command.puml` para referência visual do padrão.
