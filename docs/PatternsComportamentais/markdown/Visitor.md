# Visitor

O padrão Visitor permite definir novas operações sobre uma estrutura de objetos sem modificar as classes dos elementos sobre os quais opera.

## Exemplo 1: Estrutura de Documentos com Visitantes

Neste exemplo, diferentes visitantes realizam operações sobre elementos de um documento.

```csharp
public abstract class Visitor {
    public abstract void VisitParagraph(Paragraph paragraph);
    public abstract void VisitImage(ImageElement image);
}

public class PrintVisitor : Visitor {
    public override void VisitParagraph(Paragraph paragraph) {
        Console.WriteLine($"Parágrafo: {paragraph.Text}");
    }
    public override void VisitImage(ImageElement image) {
        Console.WriteLine($"Imagem: {image.Url}");
    }
}

public abstract class DocumentElement {
    public abstract void Accept(Visitor visitor);
}

public class Paragraph : DocumentElement {
    public string Text { get; set; }
    public override void Accept(Visitor visitor) {
        visitor.VisitParagraph(this);
    }
}

public class ImageElement : DocumentElement {
    public string Url { get; set; }
    public override void Accept(Visitor visitor) {
        visitor.VisitImage(this);
    }
}

public class Document {
    private List<DocumentElement> elements = new List<DocumentElement>();
    public void Add(DocumentElement element) => elements.Add(element);
    public void Accept(Visitor visitor) {
        foreach (var e in elements) e.Accept(visitor);
    }
}

class Program {
    static void Main(string[] args) {
        var doc = new Document();
        doc.Add(new Paragraph { Text = "Olá mundo!" });
        doc.Add(new ImageElement { Url = "img.png" });
        var printVisitor = new PrintVisitor();
        doc.Accept(printVisitor);
        // Saída:
        // Parágrafo: Olá mundo!
        // Imagem: img.png
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Visitor {
        +VisitParagraph(Paragraph)
        +VisitImage(ImageElement)
    }
    class PrintVisitor
    class DocumentElement {
        +Accept(Visitor)
    }
    class Paragraph {
        +Text
        +Accept(Visitor)
    }
    class ImageElement {
        +Url
        +Accept(Visitor)
    }
    class Document {
        +Add(DocumentElement)
        +Accept(Visitor)
    }
    Visitor <|-- PrintVisitor
    DocumentElement <|-- Paragraph
    DocumentElement <|-- ImageElement
    Document o-- DocumentElement
    Paragraph ..> Visitor
    ImageElement ..> Visitor
    Document ..> Visitor
```

---

## Exemplo 2: Implementação Clássica (do projeto)

No projeto, visitantes realizam operações sobre elementos concretos.

```csharp
public abstract class Visitor {
    public abstract void VisitConcreteElementA(ConcreteElementA concreteElementA);
    public abstract void VisitConcreteElementB(ConcreteElementB concreteElementB);
}

public class ConcreteVisitor1 : Visitor {
    public override void VisitConcreteElementA(ConcreteElementA concreteElementA) {
        Console.WriteLine($"{concreteElementA.GetType().Name} visitado por {this.GetType().Name}");
    }
    public override void VisitConcreteElementB(ConcreteElementB concreteElementB) {
        Console.WriteLine($"{concreteElementB.GetType().Name} visitado por {this.GetType().Name}");
    }
}

public class ConcreteVisitor2 : Visitor {
    public override void VisitConcreteElementA(ConcreteElementA concreteElementA) {
        Console.WriteLine($"{concreteElementA.GetType().Name} visitado por {this.GetType().Name}");
    }
    public override void VisitConcreteElementB(ConcreteElementB concreteElementB) {
        Console.WriteLine($"{concreteElementB.GetType().Name} visitado por {this.GetType().Name}");
    }
}

public abstract class Element {
    public abstract void Accept(Visitor visitor);
}

public class ConcreteElementA : Element {
    public override void Accept(Visitor visitor) {
        visitor.VisitConcreteElementA(this);
    }
}

public class ConcreteElementB : Element {
    public override void Accept(Visitor visitor) {
        visitor.VisitConcreteElementB(this);
    }
}

public class ObjectStruture {
    private List<Element> elementos = new List<Element>();
    public void Anexar(Element elemento) => elementos.Add(elemento);
    public void Desanexar(Element elemento) => elementos.Remove(elemento);
    public void Accept(Visitor visitor) {
        foreach (var elemento in elementos) elemento.Accept(visitor);
    }
}

class Program {
    static void Main(string[] args) {
        var o = new ObjectStruture();
        o.Anexar(new ConcreteElementA());
        o.Anexar(new ConcreteElementB());
        var v1 = new ConcreteVisitor1();
        var v2 = new ConcreteVisitor2();
        o.Accept(v1);
        o.Accept(v2);
        // Saída:
        // ConcreteElementA visitado por ConcreteVisitor1
        // ConcreteElementB visitado por ConcreteVisitor1
        // ConcreteElementA visitado por ConcreteVisitor2
        // ConcreteElementB visitado por ConcreteVisitor2
    }
}
```

### Diagrama Mermaid
```mermaid
classDiagram
    class Visitor {
        +VisitConcreteElementA(ConcreteElementA)
        +VisitConcreteElementB(ConcreteElementB)
    }
    class ConcreteVisitor1
    class ConcreteVisitor2
    class Element {
        +Accept(Visitor)
    }
    class ConcreteElementA {
        +Accept(Visitor)
    }
    class ConcreteElementB {
        +Accept(Visitor)
    }
    class ObjectStruture {
        +Anexar(Element)
        +Desanexar(Element)
        +Accept(Visitor)
    }
    Visitor <|-- ConcreteVisitor1
    Visitor <|-- ConcreteVisitor2
    Element <|-- ConcreteElementA
    Element <|-- ConcreteElementB
    ObjectStruture o-- Element
    ConcreteElementA ..> Visitor
    ConcreteElementB ..> Visitor
    ObjectStruture ..> Visitor
```

---

## Vantagens
- Permite adicionar operações sem modificar as classes dos elementos
- Facilita extensão de funcionalidades
- Mantém o princípio aberto/fechado

## Quando usar?
- Quando há necessidade de realizar múltiplas operações sobre uma estrutura de objetos
- Para evitar poluir as classes dos elementos com múltiplos métodos

---

> Veja também o diagrama de classes em `Visitor.puml` para referência visual do padrão.
