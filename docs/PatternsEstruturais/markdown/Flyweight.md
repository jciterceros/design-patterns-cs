# Flyweight

O padrão Flyweight permite compartilhar objetos para economizar memória, especialmente quando muitos objetos semelhantes são criados. Ele separa o estado compartilhado do estado único de cada instância.

## Exemplo 1: Flyweight para Caracteres

Neste exemplo, cada caractere é compartilhado e reutilizado, economizando memória.

```csharp
public class CaracterFlyweight {
    private char simbolo;
    public CaracterFlyweight(char simbolo) { this.simbolo = simbolo; }
    public void Exibe(int posicao) {
        Console.WriteLine($"Caractere: {simbolo} na posição {posicao}");
    }
}

public class CaracterFactory {
    private Dictionary<char, CaracterFlyweight> pool = new Dictionary<char, CaracterFlyweight>();
    public CaracterFlyweight Get(char simbolo) {
        if (!pool.ContainsKey(simbolo)) pool[simbolo] = new CaracterFlyweight(simbolo);
        return pool[simbolo];
    }
}

class Program {
    static void Main(string[] args) {
        var factory = new CaracterFactory();
        string texto = "ABAB";
        for (int i = 0; i < texto.Length; i++) {
            var fly = factory.Get(texto[i]);
            fly.Exibe(i);
        }
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class CaracterFlyweight {
        -simbolo: char
        +Exibe(int)
    }
    class CaracterFactory {
        -pool: Dictionary<char, CaracterFlyweight>
        +Get(char)
    }
    CaracterFactory o-- CaracterFlyweight
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, tartarugas de diferentes cores são compartilhadas e reutilizadas.

```csharp
public abstract class Tartaruga {
    protected string condicao;
    protected string acao;
    public string Cor { get; set; }
    public abstract void Mostra(string cor);
}

public class Azul : Tartaruga {
    public Azul() {
        condicao = "Tartaruga dentro do casco, ";
        acao = "rodando no chão - ";
    }
    public override void Mostra(string cor) {
        Cor = cor;
        Console.WriteLine(condicao + acao + cor.ToUpper());
    }
}
// ... Verde, Vermelha, Laranja semelhantes ...

public class Fabrica_Flyweight {
    private Dictionary<string, Tartaruga> lista_de_tartarugas = new Dictionary<string, Tartaruga>();
    public Tartaruga GetTartaruga(string cor) {
        if (!lista_de_tartarugas.ContainsKey(cor)) {
            switch (cor) {
                case "azul": lista_de_tartarugas[cor] = new Azul(); break;
                // ... outras cores ...
            }
        }
        return lista_de_tartarugas[cor];
    }
}

class Program {
    static void Main(string[] args) {
        var fabrica = new Fabrica_Flyweight();
        var tartaruga = fabrica.GetTartaruga("azul");
        tartaruga.Mostra("azul");
        tartaruga = fabrica.GetTartaruga("verde");
        tartaruga.Mostra("verde");
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Tartaruga {
        +Cor
        +Mostra(string)
    }
    class Azul
    class Verde
    class Vermelha
    class Laranja
    class Fabrica_Flyweight {
        -lista_de_tartarugas: Dictionary<string, Tartaruga>
        +GetTartaruga(string)
    }
    Tartaruga <|-- Azul
    Tartaruga <|-- Verde
    Tartaruga <|-- Vermelha
    Tartaruga <|-- Laranja
    Fabrica_Flyweight o-- Tartaruga
```

---

## Vantagens
- Reduz uso de memória
- Compartilha objetos semelhantes
- Facilita gerenciamento de grandes quantidades de objetos

## Quando usar?
- Quando há muitos objetos semelhantes
- Para otimizar uso de recursos

---

> Veja também o diagrama de classes em `Flyweight.puml` para referência visual do padrão.
