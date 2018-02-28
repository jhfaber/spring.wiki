# Spring 

## CDI

In Spring is a feature important, it had one container of beans, it make that it can inject automatically  objects in the different classes.

## Five [SOLID](https://springframework.guru/solid-principles-object-oriented-programming/) software engineering principles

To write well-designed code that are more readable, that are some rules and principles that would lead good code.
- Single responsibility
- Open / Closed
- Liskov Substitution
- Interface Segregation
- Dependency Inversion

### Single Responsibility Principle
Everything class have just doing one thing, view impress, logic, initialize var etc

One good example of doing a single responsibility principle.

    class Text {
        String text;
        String author;
        int length;
        String getText() { ... }
        void setText(String s) { ... }
        String getAuthor() { ... }
        void setAuthor(String s) { ... }
        int getLength() { ... }
        void setLength(int k) { ... }
        /*methods that change the text*/
        void allLettersToUpperCase() { ... }
        void findSubTextAndDelete(String s) { ... }
    }
    class Printer {
        Text text;
        Printer(Text t) {
           this.text = t;
        }
        void printText() { ... }
    }

We have divided the responsibilities of editing text and printing text between tow classes, if an error occurred, we can debugging where the mistake is easier. There is less risk of accidentally introducing software bugs, since you're modifying a smaller portion of code. 


### Open Closed Principle 

Software entities (classes, modules, functions etc.) should be open for extension, but closed for modification.

- Open for extension: inheritance or polymorphism.
- Closed for modification: The source code of such a module remains unchanged.

That is the managed of the interfaces with their implementations, it is for the class don't have any changed in the future with other requirements. 

### Liskov Substitution Principle 

Basically, it is a form to we can have inherent in our classes but in one form that we can not inherent one feature or attribute that not belong for the child, for example we have vehicles but not every vehicle have engine. We can divided between two kinds of vehicles, with engine and without engine. 

- Should not be forced to depend on methods that they do not use.

## Interface Segregation Principle
Short interfaces that only have the necessary. separate the main interface into multiple role interfaces as example an toy.
Toy.java

    package guru.springframework.blog.interfacesegregationprinciple;
    public interface Toy {
         void setPrice(double price);
         void setColor(String color);
    }

Movable.java

    package guru.springframework.blog.interfacesegregationprinciple;
    public interface Movable {
        void move();
    }

Flyable.java

    package guru.springframework.blog.interfacesegregationprinciple;
    public interface Flyable {
        void fly();
    }

### Dependency Inversion Inversion Principle
- High-level modules should not depend on low-level modules. Both should depend on abstractions. 
- Abstractions should not depend on details. Details should depend on abstractions. 







