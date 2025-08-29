# Memento

O padrão Memento permite capturar e restaurar o estado interno de um objeto sem violar seu encapsulamento. É útil para implementar funcionalidades de desfazer/refazer.

## Exemplo 1: Editor de Texto com Desfazer

Neste exemplo, um editor de texto pode salvar e restaurar seu estado usando mementos.

```csharp
public class TextEditor {
    public string Content { get; set; }
    public Memento Save() => new Memento(Content);
    public void Restore(Memento memento) => Content = memento.Content;
}

public class Memento {
    public string Content { get; }
    public Memento(string content) { Content = content; }
}

public class History {
    private Stack<Memento> _history = new Stack<Memento>();
    public void Push(Memento m) => _history.Push(m);
    public Memento Pop() => _history.Pop();
}

class Program {
    static void Main(string[] args) {
        var editor = new TextEditor();
        var history = new History();
        editor.Content = "Versão 1";
        history.Push(editor.Save());
        editor.Content = "Versão 2";
        history.Push(editor.Save());
        editor.Content = "Versão 3";
        Console.WriteLine(editor.Content); // Versão 3
        editor.Restore(history.Pop());
        Console.WriteLine(editor.Content); // Versão 2
        editor.Restore(history.Pop());
        Console.WriteLine(editor.Content); // Versão 1
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class TextEditor {
        +Content
        +Save()
        +Restore(Memento)
    }
    class Memento {
        +Content
    }
    class History {
        +Push(Memento)
        +Pop()
    }
    TextEditor o-- Memento
    History o-- Memento
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o Originator cria mementos para salvar seu estado, e o Caretaker armazena e restaura esses mementos.

```csharp
public class Originator {
    private string _state;
    public string State {
        get => _state;
        set {
            _state = value;
            Console.WriteLine($"State = {value}");
        }
    }
    public Memento CreateMemento() => new Memento(_state);
    public void SetMemento(Memento memento) {
        Console.WriteLine("Restaurando o estado...");
        State = memento.State;
    }
}

public class Memento {
    public string State { get; }
    public Memento(string state) { State = state; }
}

public class Caretaker {
    public Memento Memento { get; set; }
}

class Program {
    static void Main(string[] args) {
        var o = new Originator { State = "On" };
        var c = new Caretaker { Memento = o.CreateMemento() };
        o.State = "Off";
        o.SetMemento(c.Memento);
        // Saída:
        // State = On
        // State = Off
        // Restaurando o estado...
        // State = On
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Originator {
        -_state: string
        +State: string
        +CreateMemento()
        +SetMemento(Memento)
    }
    class Memento {
        +State: string
        +Memento(string)
    }
    class Caretaker {
        +Memento: Memento
    }
    Originator o-- Memento
    Caretaker o-- Memento
```

---

## Vantagens
- Permite desfazer/refazer operações facilmente
- Mantém o encapsulamento do estado
- Simples de implementar

## Quando usar?
- Para implementar histórico de estados
- Para desfazer/refazer operações

---

> Veja também o diagrama de classes em `Memento.puml` para referência visual do padrão.
