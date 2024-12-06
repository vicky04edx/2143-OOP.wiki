# UML Diagrams and Modeling

- Unified Modeling Language (UML) is a tool used for modeling. Its main purpose is to provide a clear way to show how a system is designed. UML is similar to blueprints used in other engineering fields. However, it is not a programming language; it is a visual language.

## UML Diagrams in OOP:
1. Class Diagram
- Represents the structure of a system, including classes, their attributes, methods, and relationships.
Shows associations like inheritance, aggregation, and composition
2. Use Case Diagram
- Represents the interactions between users (actors) and the system.
- Useful for identifying requirements.
3. Sequence Diagram
- Models the interaction between objects in a specific sequence.
- Shows the flow of messages and operations.
4. Activity Diagram
- Represents processes in a system.
- Useful for visualizing logic like loops and conditions.
5. State Diagram
- Represents the states of an object and transitions between them.
- Useful for modeling finite state machines
6. Component Diagram
- Represents the physical components (files, libraries) and their relationships.
- Used for system architecture.
7. Deployment Diagram
- Models the physical deployment of software on hardware.
- Useful for distributed systems.

## Example: Class Diagram in OOP
```plaintext
+------------------+        +-------------------+
|    Class: Book   |        |   Class: Author   |
+------------------+        +-------------------+
| - title: string  |        | - name: string    |
| - isbn: string   |        |                   |
|                  |        +-------------------+
+------------------+        | + writeBook():    |
| + borrow(): void |        |                   |
| + return(): void |        +-------------------+
+------------------+
          ^
          |
          |  Composition
          |
+------------------+
| Class: Library   |
+------------------+
| - books: list    |
|                  |
+------------------+
| + addBook(): void|
| + findBook():Book|
+------------------+
```

Sources: 

https://www.geeksforgeeks.org/unified-modeling-language-uml-introduction/ 

UML diagram: ChatGPT