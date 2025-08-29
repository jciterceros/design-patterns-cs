# Singleton

O padrão Singleton garante que uma classe tenha apenas uma instância e fornece um ponto global de acesso a ela. É útil para recursos compartilhados, como conexões de banco de dados ou configurações globais.

## Exemplo 1: Logger Global

Neste exemplo, o Singleton é usado para garantir que todas as mensagens de log sejam enviadas para a mesma instância.

```csharp
public sealed class Logger {
    private static Logger instancia = null;
    private Logger() {}
    public static Logger Instancia {
        get {
            if (instancia == null) instancia = new Logger();
            return instancia;
        }
    }
    public void Log(string msg) {
        Console.WriteLine($"LOG: {msg}");
    }
}

class Program {
    static void Main(string[] args) {
        var logger1 = Logger.Instancia;
        logger1.Log("Mensagem 1");
        var logger2 = Logger.Instancia;
        logger2.Log("Mensagem 2");
        Console.WriteLine(object.ReferenceEquals(logger1, logger2)); // True
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Logger {
        -instancia: Logger
        +Instancia: Logger
        +Log(string)
    }
    Logger <.. Program
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, a classe `BolaComSingleton` garante que só existe uma bola em jogo, enquanto `BolaSemSingleton` permite múltiplas bolas.

```csharp
public sealed class BolaComSingleton {
    private static BolaComSingleton instancia = null;
    private BolaComSingleton() {}
    public static BolaComSingleton GetInstancia {
        get {
            if (instancia == null) {
                instancia = new BolaComSingleton();
                Console.WriteLine("Bola em Jogo!");
            }
            return instancia;
        }
    }
    public void Mensagem(string msg) {
        Console.WriteLine(msg);
    }
}

public class BolaSemSingleton {
    public BolaSemSingleton() {
        Console.WriteLine("Bola em Jogo!");
    }
    public void Mensagem(string msg) {
        Console.WriteLine(msg);
    }
}

class Program {
    static void Main(string[] args) {
        UsandoSingleton();
        Console.WriteLine("\n");
        UsandoMetodoTradicional();
    }
    public static void UsandoSingleton() {
        var jogador_1 = BolaComSingleton.GetInstancia;
        jogador_1.Mensagem("Jogador 1: A bola está comigo no meio de campo");
        var jogador_2 = BolaComSingleton.GetInstancia;
        jogador_2.Mensagem("Jogador2: recebeu a bola");
        var jogador_3 = BolaComSingleton.GetInstancia;
        jogador_3.Mensagem("Jogador 3: recebeu o lançamento na linha de fundo");
    }
    public static void UsandoMetodoTradicional() {
        var jogador_1 = new BolaSemSingleton();
        jogador_1.Mensagem("Jogador 1: A bola está comigo no meio de campo");
        var jogador_2 = new BolaSemSingleton();
        jogador_2.Mensagem("Jogador2: recebeu a bola");
        var jogador_3 = new BolaSemSingleton();
        jogador_3.Mensagem("Jogador 3: recebeu o lançamento na linha de fundo");
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class BolaComSingleton {
        -instancia: BolaComSingleton
        +GetInstancia: BolaComSingleton
        +Mensagem(string)
    }
    class BolaSemSingleton {
        +BolaSemSingleton()
        +Mensagem(string)
    }
    class Program {
        +UsandoSingleton()
        +UsandoMetodoTradicional()
    }
    Program ..> BolaComSingleton
    Program ..> BolaSemSingleton
```

---

## Vantagens
- Garante instância única
- Controle global de acesso
- Útil para recursos compartilhados

## Quando usar?
- Quando só pode existir uma instância de uma classe
- Para gerenciar recursos globais

---

> Veja também o diagrama de classes em `Singleton.puml` para referência visual do padrão.
