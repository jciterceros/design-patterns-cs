# Builder

O padrão Builder separa a construção de um objeto complexo da sua representação, permitindo que o mesmo processo de construção crie diferentes representações.

## Exemplo 1: Montagem de Sanduíches

Neste exemplo, o Builder monta diferentes tipos de sanduíches passo a passo.

```csharp
public class Sanduiche {
    public string Pao { get; set; }
    public string Recheio { get; set; }
    public string Molho { get; set; }
    public override string ToString() => $"Pão: {Pao}, Recheio: {Recheio}, Molho: {Molho}";
}

public interface ISanduicheBuilder {
    void BuildPao();
    void BuildRecheio();
    void BuildMolho();
    Sanduiche Sanduiche { get; }
}

public class SanduicheNaturalBuilder : ISanduicheBuilder {
    private Sanduiche sanduiche = new Sanduiche();
    public void BuildPao() => sanduiche.Pao = "Integral";
    public void BuildRecheio() => sanduiche.Recheio = "Frango";
    public void BuildMolho() => sanduiche.Molho = "Iogurte";
    public Sanduiche Sanduiche => sanduiche;
}

public class SanduicheSimplesBuilder : ISanduicheBuilder {
    private Sanduiche sanduiche = new Sanduiche();
    public void BuildPao() => sanduiche.Pao = "Branco";
    public void BuildRecheio() => sanduiche.Recheio = "Presunto";
    public void BuildMolho() => sanduiche.Molho = "Maionese";
    public Sanduiche Sanduiche => sanduiche;
}

public class Cozinha {
    public void Montar(ISanduicheBuilder builder) {
        builder.BuildPao();
        builder.BuildRecheio();
        builder.BuildMolho();
    }
}

class Program {
    static void Main(string[] args) {
        var cozinha = new Cozinha();
        var builder = new SanduicheNaturalBuilder();
        cozinha.Montar(builder);
        Console.WriteLine(builder.Sanduiche);
        builder = new SanduicheSimplesBuilder();
        cozinha.Montar(builder);
        Console.WriteLine(builder.Sanduiche);
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Sanduiche {
        +Pao
        +Recheio
        +Molho
        +ToString()
    }
    class ISanduicheBuilder {
        +BuildPao()
        +BuildRecheio()
        +BuildMolho()
        +Sanduiche
    }
    class SanduicheNaturalBuilder
    class SanduicheSimplesBuilder
    class Cozinha {
        +Montar(ISanduicheBuilder)
    }
    ISanduicheBuilder <|.. SanduicheNaturalBuilder
    ISanduicheBuilder <|.. SanduicheSimplesBuilder
    SanduicheNaturalBuilder o-- Sanduiche
    SanduicheSimplesBuilder o-- Sanduiche
    Cozinha ..> ISanduicheBuilder
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o Builder monta diferentes tipos de celulares passo a passo.

```csharp
public interface ICelular {
    void BuildTela();
    void BuildBateria();
    void BuildSistema();
    void BuildCamera();
    Celular Celular { get; }
}

public class AndroidBuilder : ICelular {
    private Celular celular = new Celular("Android");
    public void BuildTela() => celular.tela = "7";
    public void BuildBateria() => celular.bateria = "MAH_1500";
    public void BuildSistema() => celular.sistema = "Android 4.5";
    public void BuildCamera() => celular.camera = "15 MP";
    public Celular Celular => celular;
}

public class IphoneBuilder : ICelular {
    private Celular celular = new Celular("Iphone");
    public void BuildTela() => celular.tela = "9";
    public void BuildBateria() => celular.bateria = "MAH_1500";
    public void BuildSistema() => celular.sistema = "iOS 11";
    public void BuildCamera() => celular.camera = "16 MP";
    public Celular Celular => celular;
}

public class Celular {
    public Celular(string nome) { Nome = nome; }
    public string Nome { get; set; }
    public string tela { get; set; }
    public string bateria { get; set; }
    public string sistema { get; set; }
    public string camera { get; set; }
    public override string ToString() {
        return $"\t{Nome} \nBateria:\t{bateria}\nTela:\t\t{tela}\nSistema:\t{sistema}\nCamera:\t\t{camera}";
    }
}

public class Fabricante {
    public void Construtor(ICelular celularBuilder) {
        celularBuilder.BuildBateria();
        celularBuilder.BuildSistema();
        celularBuilder.BuildTela();
        celularBuilder.BuildCamera();
    }
}

class Program {
    static void Main(string[] args) {
        var fabricante = new Fabricante();
        ICelular celularBuilder = new IphoneBuilder();
        fabricante.Construtor(celularBuilder);
        Console.WriteLine($"Celular Fabricado: \n\n{celularBuilder.Celular}");
        celularBuilder = new AndroidBuilder();
        fabricante.Construtor(celularBuilder);
        Console.WriteLine($"Celular Fabricado: \n\n{celularBuilder.Celular}");
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class ICelular {
        +BuildTela()
        +BuildBateria()
        +BuildSistema()
        +BuildCamera()
        +Celular
    }
    class AndroidBuilder {
        -celular: Celular
        +AndroidBuilder()
        +BuildTela()
        +BuildBateria()
        +BuildSistema()
        +BuildCamera()
        +Celular
    }
    class IphoneBuilder {
        -celular: Celular
        +IphoneBuilder()
        +BuildTela()
        +BuildBateria()
        +BuildSistema()
        +BuildCamera()
        +Celular
    }
    class Celular {
        +Nome
        +tela
        +bateria
        +sistema
        +camera
        +ToString()
    }
    class Fabricante {
        +Construtor(ICelular)
    }
    ICelular <|.. AndroidBuilder
    ICelular <|.. IphoneBuilder
    AndroidBuilder o-- Celular
    IphoneBuilder o-- Celular
    Fabricante ..> ICelular
```

---

## Vantagens
- Facilita a criação de objetos complexos
- Permite diferentes representações para o mesmo processo de construção
- Desacopla a construção da representação

## Quando usar?
- Para criar objetos complexos passo a passo
- Quando diferentes representações de um objeto são necessárias

---

> Veja também o diagrama de classes em `Builder.puml` para referência visual do padrão.
