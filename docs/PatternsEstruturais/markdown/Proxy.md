# Proxy

O padrão Proxy fornece um substituto ou representante para outro objeto, controlando o acesso a ele. É útil para adicionar controle de acesso, cache, lazy loading ou logging.

## Exemplo 1: Proxy de Imagem

Neste exemplo, o proxy carrega uma imagem apenas quando necessário.

```csharp
public interface IImagem {
    void Exibir();
}

public class ImagemReal : IImagem {
    private string arquivo;
    public ImagemReal(string arquivo) { this.arquivo = arquivo; Carregar(); }
    private void Carregar() { Console.WriteLine($"Carregando {arquivo}"); }
    public void Exibir() { Console.WriteLine($"Exibindo {arquivo}"); }
}

public class ImagemProxy : IImagem {
    private string arquivo;
    private ImagemReal imagemReal;
    public ImagemProxy(string arquivo) { this.arquivo = arquivo; }
    public void Exibir() {
        if (imagemReal == null) imagemReal = new ImagemReal(arquivo);
        imagemReal.Exibir();
    }
}

class Program {
    static void Main(string[] args) {
        IImagem img = new ImagemProxy("foto.png");
        img.Exibir(); // Carrega e exibe
        img.Exibir(); // Só exibe
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class IImagem {
        +Exibir()
    }
    class ImagemReal {
        -arquivo: string
        +Exibir()
    }
    class ImagemProxy {
        -arquivo: string
        -imagemReal: ImagemReal
        +Exibir()
    }
    IImagem <|.. ImagemReal
    IImagem <|.. ImagemProxy
    ImagemProxy o-- ImagemReal
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, o proxy controla o acesso ao objeto real.

```csharp
public abstract class Subject {
    public abstract void Requisicao();
}

public class RealSubject : Subject {
    public override void Requisicao() {
        Console.WriteLine("Chamando RealSubject.Request()");
    }
}

public class Proxy : Subject {
    private RealSubject realSubject;
    public override void Requisicao() {
        if (realSubject == null) realSubject = new RealSubject();
        realSubject.Requisicao();
    }
}

class Program {
    static void Main(string[] args) {
        var proxy = new Proxy();
        proxy.Requisicao();
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Subject {
        +Requisicao()
    }
    class RealSubject {
        +Requisicao()
    }
    class Proxy {
        -realSubject: RealSubject
        +Requisicao()
    }
    Subject <|-- RealSubject
    Subject <|-- Proxy
    Proxy o-- RealSubject
```

---

## Vantagens
- Controle de acesso ao objeto real
- Suporte a lazy loading, cache, logging
- Mantém interface consistente

## Quando usar?
- Para controlar acesso a objetos sensíveis ou pesados
- Para adicionar funcionalidades sem alterar o objeto real

---

> Veja também o diagrama de classes em `Proxy.puml` para referência visual do padrão.
