# Padrões Comportamentais

Os padrões comportamentais são um grupo de design patterns que tratam da comunicação entre objetos e da forma como eles interagem e distribuem responsabilidades. Eles ajudam a tornar o sistema mais flexível e desacoplado, facilitando a manutenção e evolução do código.

## Lista de Padrões Comportamentais

Abaixo estão os principais padrões comportamentais, com links para suas respectivas documentações e diagramas:

| Padrão                | Descrição breve                                                                 | Documentação | Diagrama |
|-----------------------|-------------------------------------------------------------------------------|--------------|----------|
| Chain of Responsibility | Permite que vários objetos tratem uma solicitação, formando uma cadeia.        | [ChainOfResponsability.md](markdown/ChainOfResponsability.md) | [ChainOfResponsibility.puml](plantuml/ChainOfResponsibility.puml) / ![Diagrama](diagram/ChainOfResponsibility.png) |
| Command               | Encapsula uma solicitação como um objeto, permitindo parametrização e filas.    | [Command.md](markdown/Command.md) | [Command.puml](plantuml/Command.puml) / ![Diagrama](diagram/Command.png) |
| Interpreter           | Define uma representação para uma gramática e um interpretador para ela.       | [Interpreter.md](markdown/Interpreter.md) | [Interpreter.puml](plantuml/Interpreter.puml) / ![Diagrama](diagram/Interpreter.png) |
| Iterator              | Permite percorrer elementos de uma coleção sem expor sua representação interna.| [Iterator.md](markdown/Iterator.md) | [Iterator.puml](plantuml/Iterator.puml) / ![Diagrama](diagram/Iterator.png) |
| Mediator              | Centraliza a comunicação entre objetos, reduzindo dependências diretas.        | [Mediator.md](markdown/Mediator.md) | [Mediator.puml](plantuml/Mediator.puml) / ![Diagrama](diagram/Mediator.png) |
| Memento               | Permite capturar e restaurar o estado interno de um objeto sem violar o encapsulamento. | [Memento.md](markdown/Memento.md) | [Memento.puml](plantuml/Memento.puml) / ![Diagrama](diagram/Memento.png) |
| Observer              | Define uma dependência um-para-muitos entre objetos, notificando-os automaticamente sobre mudanças. | [Observer.md](markdown/Observer.md) | [Observer.puml](plantuml/Observer.puml) / ![Diagrama](diagram/Observer.png) |
| State                 | Permite que um objeto altere seu comportamento quando seu estado interno muda. | [State.md](markdown/State.md) | [State.puml](plantuml/State.puml) / ![Diagrama](diagram/State.png) |
| Strategy              | Define uma família de algoritmos, encapsula cada um e os torna intercambiáveis.| [Strategy.md](markdown/Strategy.md) | [Strategy.puml](plantuml/Strategy.puml) / ![Diagrama](diagram/Strategy.png) |
| Template Method       | Define o esqueleto de um algoritmo, delegando etapas para subclasses.          | [TemplateMethod.md](markdown/TemplateMethod.md) | [TemplateMethod.puml](plantuml/TemplateMethod.puml) / ![Diagrama](diagram/TemplateMethod.png) |
| Visitor               | Permite adicionar operações a objetos de uma estrutura sem modificar as classes.| [Visitor.md](markdown/Visitor.md) | [Visitor.puml](plantuml/Visitor.puml) / ![Diagrama](diagram/Visitor.png) |

## Como usar este material

- Consulte a documentação de cada padrão para entender seu funcionamento, vantagens e exemplos de uso.
- Analise os diagramas para visualizar a estrutura e interação entre os componentes.
- Experimente implementar os padrões em projetos práticos para fixar o conhecimento.

---

> Este material faz parte do trabalho sobre Patterns Comportamentais, abordando os principais padrões utilizados em projetos de software orientados a objetos.
