# Factory Method

O padrão Factory Method define uma interface para criar um objeto, mas permite que subclasses decidam qual classe instanciar. Ele permite que uma classe delegue a responsabilidade de instanciar para subclasses.

## Exemplo 1: Fábrica de Animais

Neste exemplo, uma fábrica retorna diferentes animais conforme o pedido.

```csharp
public interface IAnimal {
    void Falar();
}

public class Cachorro : IAnimal {
    public void Falar() => Console.WriteLine("Au au!");
}

public class Gato : IAnimal {
    public void Falar() => Console.WriteLine("Miau!");
}

public class AnimalFactory {
    public IAnimal CriarAnimal(string tipo) {
        switch (tipo) {
            case "cachorro": return new Cachorro();
            case "gato": return new Gato();
            default: return null;
        }
    }
}

class Program {
    static void Main(string[] args) {
        var factory = new AnimalFactory();
        var animal = factory.CriarAnimal("cachorro");
        animal.Falar(); // Au au!
        animal = factory.CriarAnimal("gato");
        animal.Falar(); // Miau!
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class IAnimal {
        +Falar()
    }
    class Cachorro
    class Gato
    class AnimalFactory {
        +CriarAnimal(string)
    }
    IAnimal <|.. Cachorro
    IAnimal <|.. Gato
    AnimalFactory ..> IAnimal
    AnimalFactory ..> Cachorro
    AnimalFactory ..> Gato
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, a fábrica retorna diferentes personagens de acordo com a escolha do usuário.

```csharp
public interface IPersonagem {
    void Escolhido();
}

public class LiuKang : IPersonagem {
    public void Escolhido() { Console.WriteLine("Liu Kang"); }
}

public class SubZero : IPersonagem {
    public void Escolhido() { Console.WriteLine("SubZero"); }
}

public class Scorpion : IPersonagem {
    public void Escolhido() { Console.WriteLine("Scorpion"); }
}

public class FactoryMethod {
    public IPersonagem Escolher_Personagem(string personagem) {
        switch (personagem) {
            case "Liu Kang": return new LiuKang();
            case "SubZero": return new SubZero();
            case "Scorpion": return new Scorpion();
            default: return null;
        }
    }
}

class Program {
    static void Main(string[] args) {
        var fm = new FactoryMethod();
        Console.WriteLine("Liu Kang | SubZero | Scorpion");
        Console.WriteLine();
        Console.WriteLine("Escolha seu Personagem");
        string escolha = Console.ReadLine();
        var personagem = fm.Escolher_Personagem(escolha);
        Console.WriteLine();
        Console.WriteLine("Você vai jogar com ");
        personagem.Escolhido();
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class IPersonagem {
        +Escolhido()
    }
    class LiuKang
    class SubZero
    class Scorpion
    class FactoryMethod {
        +Escolher_Personagem(string)
    }
    IPersonagem <|.. LiuKang
    IPersonagem <|.. SubZero
    IPersonagem <|.. Scorpion
    FactoryMethod ..> IPersonagem
    FactoryMethod ..> LiuKang
    FactoryMethod ..> SubZero
    FactoryMethod ..> Scorpion
```

---

## Vantagens
- Desacopla a criação do objeto do seu uso
- Facilita extensão de novas classes
- Permite instanciar objetos de forma flexível

## Quando usar?
- Quando subclasses precisam definir o tipo de objeto a ser criado
- Para evitar dependência direta de classes concretas

---

> Veja também o diagrama de classes em `FactoryMethod.puml` para referência visual do padrão.
