# Abstract Factory

O padrão Abstract Factory fornece uma interface para criar famílias de objetos relacionados sem especificar suas classes concretas. É útil para garantir consistência entre produtos de uma mesma família.

## Exemplo 1: Fábrica de Computadores

Neste exemplo, diferentes fábricas criam componentes de computadores de acordo com o tipo (gamer ou escritório).

```csharp
public abstract class ComputerFactory {
    public abstract CPU CreateCPU();
    public abstract GPU CreateGPU();
}

public class GamerFactory : ComputerFactory {
    public override CPU CreateCPU() => new HighEndCPU();
    public override GPU CreateGPU() => new HighEndGPU();
}

public class OfficeFactory : ComputerFactory {
    public override CPU CreateCPU() => new BasicCPU();
    public override GPU CreateGPU() => new BasicGPU();
}

public abstract class CPU {}
public class HighEndCPU : CPU {}
public class BasicCPU : CPU {}
public abstract class GPU {}
public class HighEndGPU : GPU {}
public class BasicGPU : GPU {}

public class Computer {
    public CPU Cpu { get; set; }
    public GPU Gpu { get; set; }
}

class Program {
    static void Main(string[] args) {
        ComputerFactory factory = new GamerFactory();
        var pc = new Computer {
            Cpu = factory.CreateCPU(),
            Gpu = factory.CreateGPU()
        };
        factory = new OfficeFactory();
        var officePc = new Computer {
            Cpu = factory.CreateCPU(),
            Gpu = factory.CreateGPU()
        };
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class ComputerFactory {
        +CreateCPU()
        +CreateGPU()
    }
    class GamerFactory
    class OfficeFactory
    class CPU
    class HighEndCPU
    class BasicCPU
    class GPU
    class HighEndGPU
    class BasicGPU
    class Computer {
        +Cpu
        +Gpu
    }
    ComputerFactory <|-- GamerFactory
    ComputerFactory <|-- OfficeFactory
    CPU <|-- HighEndCPU
    CPU <|-- BasicCPU
    GPU <|-- HighEndGPU
    GPU <|-- BasicGPU
    Computer o-- CPU
    Computer o-- GPU
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, fábricas criam carros com diferentes rodas e sistemas de som.

```csharp
public abstract class CarroFactory {
    public abstract Roda montarRoda();
    public abstract Som montarSom();
}

public class CarroLuxoFactory : CarroFactory {
    public override Roda montarRoda() => new RodaLigaLeve();
    public override Som montarSom() => new BluetoohPlayer();
}

public class CarroPopularFactory : CarroFactory {
    public override Roda montarRoda() => new RodaSimples();
    public override Som montarSom() => new CDPlayer();
}

public class Carro {
    public Roda roda { get; set; }
    public Som som { get; set; }
}

public class Roda {}
public class RodaLigaLeve : Roda {}
public class RodaSimples : Roda {}
public class Som {}
public class BluetoohPlayer : Som {}
public class CDPlayer : Som {}

public class ExecutaAbstractFactory {
    public static Carro montarCarro(string tipo) {
        CarroFactory cf = null;
        switch (tipo) {
            case "luxo": cf = new CarroLuxoFactory(); break;
            case "popular": cf = new CarroPopularFactory(); break;
        }
        var carro = new Carro();
        carro.roda = cf.montarRoda();
        carro.som = cf.montarSom();
        return carro;
    }
}

class Program {
    static void Main(string[] args) {
        var c1 = ExecutaAbstractFactory.montarCarro("luxo");
        var c2 = ExecutaAbstractFactory.montarCarro("popular");
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class CarroFactory {
        +montarRoda()
        +montarSom()
    }
    class CarroLuxoFactory
    class CarroPopularFactory
    class Carro {
        +roda
        +som
    }
    class Roda
    class RodaLigaLeve
    class RodaSimples
    class Som
    class BluetoohPlayer
    class CDPlayer
    CarroFactory <|-- CarroLuxoFactory
    CarroFactory <|-- CarroPopularFactory
    Roda <|-- RodaLigaLeve
    Roda <|-- RodaSimples
    Som <|-- BluetoohPlayer
    Som <|-- CDPlayer
    Carro o-- Roda
    Carro o-- Som
```

---

## Vantagens
- Garante consistência entre produtos de uma família
- Facilita extensão de novas famílias de produtos
- Desacopla o código cliente das classes concretas

## Quando usar?
- Quando produtos relacionados devem ser usados juntos
- Para criar famílias de objetos sem depender de implementações concretas

---

> Veja também o diagrama de classes em `AbstractFactory.puml` para referência visual do padrão.
