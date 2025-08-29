# Adapter

O padrão Adapter permite que interfaces incompatíveis trabalhem juntas, convertendo a interface de uma classe em outra esperada pelo cliente.

## Exemplo 1: Adaptador de Tomada

Neste exemplo, um adaptador permite que um plugue americano seja usado em uma tomada europeia.

```csharp
public interface ITomadaEuropeia {
    void Ligar();
}

public class TomadaEuropeia : ITomadaEuropeia {
    public void Ligar() {
        Console.WriteLine("Ligado na tomada europeia!");
    }
}

public class PlugAmericano {
    public void Conectar() {
        Console.WriteLine("Plug americano conectado!");
    }
}

public class AdaptadorAmericano : ITomadaEuropeia {
    private PlugAmericano plug;
    public AdaptadorAmericano(PlugAmericano plug) {
        this.plug = plug;
    }
    public void Ligar() {
        plug.Conectar();
    }
}

class Program {
    static void Main(string[] args) {
        ITomadaEuropeia tomada = new TomadaEuropeia();
        tomada.Ligar();
        var plugAmericano = new PlugAmericano();
        ITomadaEuropeia adaptador = new AdaptadorAmericano(plugAmericano);
        adaptador.Ligar();
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class ITomadaEuropeia {
        +Ligar()
    }
    class TomadaEuropeia
    class PlugAmericano {
        +Conectar()
    }
    class AdaptadorAmericano {
        -plug: PlugAmericano
        +AdaptadorAmericano(PlugAmericano)
        +Ligar()
    }
    ITomadaEuropeia <|.. TomadaEuropeia
    ITomadaEuropeia <|.. AdaptadorAmericano
    AdaptadorAmericano o-- PlugAmericano
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o Adapter permite que um robô seja usado como se fosse um tanque inimigo.

```csharp
public interface IAtaqueInimigo {
    void ArmaFogo();
    void Movimenta();
    void Pilotar(string piloto);
}

public class TanqueInimigo : IAtaqueInimigo {
    public void ArmaFogo() { Console.WriteLine("Tanque inimigo fez dano!"); }
    public void Movimenta() { Console.WriteLine("Tanque inimigo andou!"); }
    public void Pilotar(string piloto) { Console.WriteLine($"{piloto} está no comando do tanque!"); }
}

public class RoboInimigo {
    public void EsgamarComMaos() { Console.WriteLine("Robo inimigo esmagou com as mãos!"); }
    public void AndarFrente() { Console.WriteLine("Robo inimigo andou para frente!"); }
    public void ReagirContraHumano(string piloto) { Console.WriteLine($"Robo inimigo vai contra {piloto}!"); }
}

public class RoboInimigoAdapter : IAtaqueInimigo {
    private RoboInimigo robo;
    public RoboInimigoAdapter(RoboInimigo robo) { this.robo = robo; }
    public void ArmaFogo() { robo.EsgamarComMaos(); }
    public void Movimenta() { robo.AndarFrente(); }
    public void Pilotar(string piloto) { robo.ReagirContraHumano(piloto); }
}

class Program {
    static void Main(string[] args) {
        var tanque = new TanqueInimigo();
        var robo = new RoboInimigo();
        IAtaqueInimigo roboAdaptado = new RoboInimigoAdapter(robo);
        Console.WriteLine("Tanque:");
        tanque.Pilotar("João");
        tanque.Movimenta();
        tanque.ArmaFogo();
        Console.WriteLine("\nRobo Adaptado:");
        roboAdaptado.Pilotar("Maria");
        roboAdaptado.Movimenta();
        roboAdaptado.ArmaFogo();
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class IAtaqueInimigo {
        +ArmaFogo()
        +Movimenta()
        +Pilotar(string)
    }
    class TanqueInimigo
    class RoboInimigo {
        +EsgamarComMaos()
        +AndarFrente()
        +ReagirContraHumano(string)
    }
    class RoboInimigoAdapter {
        -robo: RoboInimigo
        +RoboInimigoAdapter(RoboInimigo)
        +ArmaFogo()
        +Movimenta()
        +Pilotar(string)
    }
    IAtaqueInimigo <|.. TanqueInimigo
    IAtaqueInimigo <|.. RoboInimigoAdapter
    RoboInimigoAdapter o-- RoboInimigo
```

---

## Vantagens
- Permite integração entre sistemas com interfaces diferentes
- Facilita reutilização de código legado
- Desacopla cliente do adaptee

## Quando usar?
- Quando é necessário adaptar uma interface existente
- Para integrar sistemas ou bibliotecas incompatíveis

---

> Veja também o diagrama de classes em `Adapter.puml` para referência visual do padrão.
