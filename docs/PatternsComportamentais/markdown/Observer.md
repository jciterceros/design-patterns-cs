# Observer

O padrão Observer define uma dependência um-para-muitos entre objetos, de modo que quando um objeto muda de estado, todos os seus dependentes são notificados automaticamente.

## Exemplo 1: Sistema de Notificação de Temperatura

Neste exemplo, sensores de temperatura notificam observadores quando o valor muda.

```csharp
public abstract class Subject {
    private List<Observer> observers = new List<Observer>();
    public void Attach(Observer observer) => observers.Add(observer);
    public void Detach(Observer observer) => observers.Remove(observer);
    public void Notify() {
        foreach (var o in observers) o.Update();
    }
}

public class TemperatureSensor : Subject {
    public int Temperature { get; set; }
}

public abstract class Observer {
    public abstract void Update();
}

public class Display : Observer {
    private TemperatureSensor sensor;
    public Display(TemperatureSensor sensor) { this.sensor = sensor; }
    public override void Update() {
        Console.WriteLine($"Nova temperatura: {sensor.Temperature}");
    }
}

class Program {
    static void Main(string[] args) {
        var sensor = new TemperatureSensor();
        sensor.Attach(new Display(sensor));
        sensor.Temperature = 25;
        sensor.Notify(); // Nova temperatura: 25
        sensor.Temperature = 30;
        sensor.Notify(); // Nova temperatura: 30
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Subject {
        +Attach(Observer)
        +Detach(Observer)
        +Notify()
    }
    class TemperatureSensor {
        +Temperature
    }
    class Observer {
        +Update()
    }
    class Display {
        +Display(TemperatureSensor)
        +Update()
    }
    Subject <|-- TemperatureSensor
    Observer <|-- Display
    TemperatureSensor o-- Display
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o Assunto notifica os Observadores quando seu estado muda.

```csharp
public abstract class Assunto {
    private List<Observador> _observadores = new List<Observador>();
    public void Anexar(Observador observador) => _observadores.Add(observador);
    public void Desanexar(Observador observador) => _observadores.Remove(observador);
    public void Notificar() {
        foreach (var item in _observadores) item.Update();
    }
}

public class AssuntoConcreto : Assunto {
    public string EstadoAssunto { get; set; }
}

public abstract class Observador {
    public abstract void Update();
}

public class ObservadorConcreto : Observador {
    private string _nome;
    private string _estadoObservador;
    private AssuntoConcreto _assunto;
    public ObservadorConcreto(AssuntoConcreto assunto, string nome) {
        _assunto = assunto;
        _nome = nome;
    }
    public override void Update() {
        _estadoObservador = _assunto.EstadoAssunto;
        Console.WriteLine($"Observador {_nome}, seu novo estado é: {_estadoObservador}");
    }
}

class Program {
    static void Main(string[] args) {
        var s = new AssuntoConcreto();
        s.Anexar(new ObservadorConcreto(s, "X"));
        s.Anexar(new ObservadorConcreto(s, "Y"));
        s.Anexar(new ObservadorConcreto(s, "Z"));
        s.EstadoAssunto = "ABC";
        s.Notificar();
        // Saída:
        // Observador X, seu novo estado é: ABC
        // Observador Y, seu novo estado é: ABC
        // Observador Z, seu novo estado é: ABC
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Assunto {
        +Anexar(Observador)
        +Desanexar(Observador)
        +Notificar()
    }
    class AssuntoConcreto {
        +EstadoAssunto
    }
    class Observador {
        +Update()
    }
    class ObservadorConcreto {
        +ObservadorConcreto(AssuntoConcreto, string)
        +Update()
    }
    Assunto <|-- AssuntoConcreto
    Observador <|-- ObservadorConcreto
    Assunto o-- Observador
    ObservadorConcreto o-- AssuntoConcreto
```

---

## Vantagens
- Facilita a comunicação entre objetos
- Permite desacoplar o emissor dos receptores
- Suporta múltiplos observadores

## Quando usar?
- Quando múltiplos objetos precisam ser notificados sobre mudanças
- Para implementar eventos e assinaturas

---

> Veja também o diagrama de classes em `Observer.puml` para referência visual do padrão.
