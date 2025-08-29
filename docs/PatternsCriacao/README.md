# Padrões de Criação

Os padrões de criação são um grupo de design patterns que tratam da criação de objetos, encapsulando a lógica de instanciação e tornando o sistema mais flexível. Eles ajudam a resolver problemas relacionados à criação de objetos, como quando criar, como criar e quais objetos criar, facilitando a manutenção e evolução do código.

## Lista de Padrões de Criação

Abaixo estão os principais padrões de criação, com links para suas respectivas documentações e diagramas:

| Padrão                | Descrição breve                                                                 | Documentação | Diagrama |
|-----------------------|-------------------------------------------------------------------------------|--------------|----------|
| Abstract Factory      | Fornece uma interface para criar famílias de objetos relacionados sem especificar suas classes concretas. | [AbstractFactory.md](markdown/AbstractFactory.md) | [AbstractFactory.puml](plantuml/AbstractFactory.puml) / ![Diagrama](diagram/AbstractFactory.png) |
| Builder               | Separa a construção de um objeto complexo de sua representação, permitindo criar diferentes representações. | [Builder.md](markdown/Builder.md) | [Builder.puml](plantuml/Builder.puml) / ![Diagrama](diagram/Builder.png) |
| Factory Method        | Define uma interface para criar objetos, mas deixa as subclasses decidirem qual classe instanciar. | [FactoryMethod.md](markdown/FactoryMethod.md) | [FactoryMethod.puml](plantuml/FactoryMethod.puml) / ![Diagrama](diagram/FactoryMethod.png) |
| Prototype             | Permite criar novos objetos clonando um protótipo existente, evitando a necessidade de conhecer suas classes. | [Prototype.md](markdown/Prototype.md) | [Prototype.puml](plantuml/Prototype.puml) / ![Diagrama](diagram/Prototype.png) |
| Singleton             | Garante que uma classe tenha apenas uma instância e fornece um ponto de acesso global a ela. | [Singleton.md](markdown/Singleton.md) | [Singleton.puml](plantuml/Singleton.puml) / ![Diagrama](diagram/Singleton.png) |

## Como usar este material

- Consulte a documentação de cada padrão para entender seu funcionamento, vantagens e exemplos de uso.
- Analise os diagramas para visualizar a estrutura e interação entre os componentes.
- Experimente implementar os padrões em projetos práticos para fixar o conhecimento.

---

> Este material faz parte do trabalho sobre Patterns de Criação, abordando os principais padrões utilizados em projetos de software orientados a objetos.
