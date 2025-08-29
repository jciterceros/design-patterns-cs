# Bridge

O padrão Bridge desacopla uma abstração da sua implementação, permitindo que ambos variem independentemente. É útil para cenários onde há múltiplas dimensões de variação.

## Exemplo 1: Controle Remoto e Dispositivo

Neste exemplo, um controle remoto pode operar diferentes dispositivos (TV, rádio) sem depender da implementação específica.

```csharp
public interface IDispositivo {
    void Ligar();
    void Desligar();
}

public class TV : IDispositivo {
    public void Ligar() => Console.WriteLine("TV ligada");
    public void Desligar() => Console.WriteLine("TV desligada");
}

public class Radio : IDispositivo {
    public void Ligar() => Console.WriteLine("Rádio ligado");
    public void Desligar() => Console.WriteLine("Rádio desligado");
}

public class ControleRemoto {
    protected IDispositivo dispositivo;
    public ControleRemoto(IDispositivo dispositivo) { this.dispositivo = dispositivo; }
    public void Ligar() { dispositivo.Ligar(); }
    public void Desligar() { dispositivo.Desligar(); }
}

class Program {
    static void Main(string[] args) {
        var tv = new TV();
        var radio = new Radio();
        var controleTv = new ControleRemoto(tv);
        var controleRadio = new ControleRemoto(radio);
        controleTv.Ligar(); // TV ligada
        controleRadio.Ligar(); // Rádio ligado
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class IDispositivo {
        +Ligar()
        +Desligar()
    }
    class TV
    class Radio
    class ControleRemoto {
        -dispositivo: IDispositivo
        +ControleRemoto(IDispositivo)
        +Ligar()
        +Desligar()
    }
    IDispositivo <|.. TV
    IDispositivo <|.. Radio
    ControleRemoto o-- IDispositivo
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, a TV pode sintonizar diferentes canais, cada um com sua própria implementação.

```csharp
public interface ICanal {
    string Canal();
    string Status();
}

public class Filme : ICanal {
    public string Canal() => "Sintonizado no Canal de Filmes";
    public string Status() => "Você está assistindo - Os Vingadores";
}

public class Documentario : ICanal {
    public string Canal() => "Sintonizado no Canal de Documentários";
    public string Status() => "Você está assistindo - A origem de TUDO";
}

public class Culinaria : ICanal {
    public string Canal() => "Sintonizado no Canal de Culinária";
    public string Status() => "Você está assistindo - Receita de Bolo de Chocolate";
}

public class SmartTv {
    public ICanal canal_atual { get; set; }
    public void ExibeCanalSintonizado() {
        if (canal_atual != null) Console.WriteLine(canal_atual.Canal());
        else Console.WriteLine("Por favor, selecione um canal!");
    }
    public void PlayTv() {
        if (canal_atual != null) Console.WriteLine(canal_atual.Status());
        else Console.WriteLine("Por favor, selecione um canal, para assistir algo!");
    }
}

class Program {
    static void Main(string[] args) {
        var minhaTv = new SmartTv();
        minhaTv.canal_atual = new Filme();
        minhaTv.ExibeCanalSintonizado();
        minhaTv.PlayTv();
        minhaTv.canal_atual = new Documentario();
        minhaTv.ExibeCanalSintonizado();
        minhaTv.PlayTv();
        minhaTv.canal_atual = new Culinaria();
        minhaTv.ExibeCanalSintonizado();
        minhaTv.PlayTv();
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class ICanal {
        +Canal()
        +Status()
    }
    class Filme
    class Documentario
    class Culinaria
    class SmartTv {
        +canal_atual
        +ExibeCanalSintonizado()
        +PlayTv()
    }
    ICanal <|.. Filme
    ICanal <|.. Documentario
    ICanal <|.. Culinaria
    SmartTv o-- ICanal
```

---

## Vantagens
- Permite variação independente de abstração e implementação
- Facilita extensão de funcionalidades
- Reduz acoplamento entre hierarquias

## Quando usar?
- Quando há múltiplas dimensões de variação
- Para desacoplar abstração da implementação

---

> Veja também o diagrama de classes em `Bridge.puml` para referência visual do padrão.
