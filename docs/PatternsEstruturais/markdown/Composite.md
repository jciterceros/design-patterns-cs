# Composite

O padrão Composite permite compor objetos em estruturas de árvore para representar hierarquias parte-todo. Objetos compostos e folhas são tratados de forma uniforme.

## Exemplo 1: Estrutura de Arquivos e Pastas

Neste exemplo, arquivos e pastas podem ser organizados em uma estrutura de árvore, onde pastas podem conter arquivos ou outras pastas.

```csharp
public abstract class FileSystemItem {
    protected string nome;
    public FileSystemItem(string nome) { this.nome = nome; }
    public abstract void Add(FileSystemItem item);
    public abstract void Remove(FileSystemItem item);
    public abstract void Display(int depth);
}

public class File : FileSystemItem {
    public File(string nome) : base(nome) {}
    public override void Add(FileSystemItem item) {
        Console.WriteLine("Não é possível adicionar a um arquivo!");
    }
    public override void Remove(FileSystemItem item) {
        Console.WriteLine("Não é possível remover de um arquivo!");
    }
    public override void Display(int depth) {
        Console.WriteLine(new string('-', depth) + nome);
    }
}

public class Folder : FileSystemItem {
    private List<FileSystemItem> children = new List<FileSystemItem>();
    public Folder(string nome) : base(nome) {}
    public override void Add(FileSystemItem item) { children.Add(item); }
    public override void Remove(FileSystemItem item) { children.Remove(item); }
    public override void Display(int depth) {
        Console.WriteLine(new string('-', depth) + nome);
        foreach (var child in children) child.Display(depth + 2);
    }
}

class Program {
    static void Main(string[] args) {
        var root = new Folder("Root");
        root.Add(new File("Arquivo1.txt"));
        var subFolder = new Folder("Subpasta");
        subFolder.Add(new File("Arquivo2.txt"));
        root.Add(subFolder);
        root.Display(1);
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class FileSystemItem {
        +Add(FileSystemItem)
        +Remove(FileSystemItem)
        +Display(int)
    }
    class File
    class Folder {
        -children: List<FileSystemItem>
        +Add(FileSystemItem)
        +Remove(FileSystemItem)
        +Display(int)
    }
    FileSystemItem <|-- File
    FileSystemItem <|-- Folder
    Folder o-- FileSystemItem
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, componentes podem ser folhas ou compostos, formando uma estrutura de árvore.

```csharp
public abstract class Componente {
    protected string nome;
    public Componente(string nome) { this.nome = nome; }
    public abstract void Adicionar(Componente c);
    public abstract void Remover(Componente c);
    public abstract void Mostrar(int profundidade);
}

public class Folha : Componente {
    public Folha(string nome) : base(nome) {}
    public override void Adicionar(Componente c) {
        Console.WriteLine("Não é possivel adicionar a folha!");
    }
    public override void Remover(Componente c) {
        Console.WriteLine("Não é possivel remover a folha!");
    }
    public override void Mostrar(int profundidade) {
        Console.WriteLine(new string('-', profundidade) + nome);
    }
}

public class Composite : Componente {
    private List<Componente> filhos = new List<Componente>();
    public Composite(string nome) : base(nome) {}
    public override void Adicionar(Componente c) { filhos.Add(c); }
    public override void Remover(Componente c) { filhos.Remove(c); }
    public override void Mostrar(int profundidade) {
        Console.WriteLine(new string('-', profundidade) + nome);
        foreach (var item in filhos) item.Mostrar(profundidade + 2);
    }
}

class Program {
    static void Main(string[] args) {
        var root = new Composite("ROOT");
        root.Adicionar(new Folha("Folha A"));
        root.Adicionar(new Folha("Folha B"));
        var comp = new Composite("Composite X");
        comp.Adicionar(new Folha("Folha XA"));
        comp.Adicionar(new Folha("Folha XB"));
        root.Adicionar(comp);
        root.Adicionar(new Folha("Folha C"));
        var folha = new Folha("Folha D");
        root.Adicionar(folha);
        root.Remover(folha);
        root.Mostrar(1);
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Componente {
        +Adicionar(Componente)
        +Remover(Componente)
        +Mostrar(int)
    }
    class Folha
    class Composite {
        -filhos: List<Componente>
        +Adicionar(Componente)
        +Remover(Componente)
        +Mostrar(int)
    }
    Componente <|-- Folha
    Componente <|-- Composite
    Composite o-- Componente
```

---

## Vantagens
- Permite tratar objetos individuais e composições de forma uniforme
- Facilita operações recursivas em estruturas de árvore
- Simplifica o código cliente

## Quando usar?
- Para representar hierarquias parte-todo
- Quando objetos podem ser compostos de outros objetos

---

> Veja também o diagrama de classes em `Composite.puml` para referência visual do padrão.
